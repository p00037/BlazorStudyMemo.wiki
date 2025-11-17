了解です！
ここでは **FluentValidation を使って「サーバー側で複数バリデーションを一括実行し、Blazor にフィールド単位で返す完全版」** を構築します。

これはエンタープライズ開発で最も採用される “鉄板構成” で、
MVC / API / Blazor / Worker 全てで同じバリデーションロジックを使い回せるメリットがあります。

---

# 🎯 目標（完全版の仕様）

* バリデーションは **すべてサーバー側で実施**（DataAnnotations はオプション）
* FluentValidation により

  * 単項目チェック
  * DB チェック
  * 業務チェック
  * 複数フィールド相関チェック
    を統一的に実行
* API の返却は **フィールド名ごとのエラー一覧**
* Blazor 側はそれを `ValidationMessageStore` に反映して UI に表示
* API は **1回のみ**
  → 「バリデーション + 登録」を同時に行う

---

# 🧩 構成

```
Shared/
  UserModel.cs

Server/
  Validators/UserModelValidator.cs
  Services/UserService.cs
  Controllers/UserController.cs

Client (Blazor)/
  Pages/Register.razor
```

---

# 1️⃣ Shared：入力モデル

```csharp
public class UserModel
{
    public string UserName { get; set; }
    public int Age { get; set; }
    public string Password { get; set; }
    public string PasswordConfirm { get; set; }
}
```

※ DataAnnotations はなくても OK。
　FluentValidation のみで統一するパターン。

---

# 2️⃣ Server：FluentValidation の Validator

`UserModelValidator.cs`

```csharp
using FluentValidation;
using Microsoft.EntityFrameworkCore;

public class UserModelValidator : AbstractValidator<UserModel>
{
    private readonly AppDbContext _db;

    public UserModelValidator(AppDbContext db)
    {
        _db = db;

        // --- 単項目チェック ---
        RuleFor(x => x.UserName)
            .NotEmpty().WithMessage("ユーザー名は必須です。")
            .MinimumLength(3).WithMessage("ユーザー名は3文字以上で入力してください。");

        RuleFor(x => x.Age)
            .GreaterThanOrEqualTo(20).WithMessage("20歳未満は登録できません。");

        // --- 複数項目の相関チェック ---
        RuleFor(x => x.Password)
            .Equal(x => x.PasswordConfirm)
            .WithMessage("パスワードが一致していません。");

        // --- DB チェック（RuleFor + MustAsync）---
        RuleFor(x => x.UserName)
            .MustAsync(BeUniqueUserName).WithMessage("このユーザー名は既に使われています。");
    }

    private async Task<bool> BeUniqueUserName(string userName, CancellationToken token)
    {
        return !await _db.Users.AnyAsync(u => u.UserName == userName, token);
    }
}
```

---

# 3️⃣ Server：API（バリデーション＋登録）

`UserController.cs`

```csharp
[ApiController]
[Route("api/[controller]")]
public class UserController : ControllerBase
{
    private readonly IValidator<UserModel> _validator;
    private readonly UserService _service;

    public UserController(IValidator<UserModel> validator, UserService service)
    {
        _validator = validator;
        _service = service;
    }

    [HttpPost("validate-and-register")]
    public async Task<IActionResult> ValidateAndRegister(UserModel model)
    {
        // FluentValidation 実行
        var result = await _validator.ValidateAsync(model);

        if (!result.IsValid)
        {
            var errors = result.Errors
                .Select(e => new FieldError(e.PropertyName, e.ErrorMessage))
                .ToList();

            return BadRequest(new ValidationResponse(false, errors));
        }

        await _service.RegisterAsync(model);

        return Ok(new ValidationResponse(true));
    }
}
```

返却 DTO：

```csharp
public record FieldError(string Field, string Message);

public class ValidationResponse
{
    public bool Success { get; }
    public List<FieldError> Errors { get; }

    public ValidationResponse(bool success, List<FieldError> errors = null)
    {
        Success = success;
        Errors = errors ?? new List<FieldError>();
    }
}
```

---

# 4️⃣ Blazor：結果を UI に反映

`Register.razor`

```razor
<EditForm EditContext="@editContext" OnValidSubmit="@HandleSubmit">
    <DataAnnotationsValidator />
    <ValidationSummary />

    <div>
        <label>ユーザー名</label>
        <InputText @bind-Value="model.UserName" />
        <ValidationMessage For="@(() => model.UserName)" />
    </div>

    <div>
        <label>年齢</label>
        <InputNumber @bind-Value="model.Age" />
        <ValidationMessage For="@(() => model.Age)" />
    </div>

    <div>
        <label>パスワード</label>
        <InputText @bind-Value="model.Password" type="password" />
    </div>

    <div>
        <label>パスワード（確認）</label>
        <InputText @bind-Value="model.PasswordConfirm" type="password" />
        <ValidationMessage For="@(() => model.PasswordConfirm)" />
    </div>

    <button type="submit">登録</button>
</EditForm>
```

---

## Blazor のコードビハインド

```csharp
@code {
    private UserModel model = new();
    private EditContext editContext;
    private ValidationMessageStore messageStore;

    protected override void OnInitialized()
    {
        editContext = new EditContext(model);
        messageStore = new ValidationMessageStore(editContext);
    }

    private async Task HandleSubmit()
    {
        messageStore.Clear();
        editContext.NotifyValidationStateChanged();

        var response = await Http.PostAsJsonAsync(
            "api/user/validate-and-register", 
            model);

        var result = await response.Content.ReadFromJsonAsync<ValidationResponse>();

        // エラーあり
        if (!result.Success)
        {
            foreach (var error in result.Errors)
            {
                var fieldIdentifier = new FieldIdentifier(model, error.Field);
                messageStore.Add(fieldIdentifier, error.Message);
            }

            editContext.NotifyValidationStateChanged();
            return;
        }

        Console.WriteLine("登録成功！");
    }
}
```

---

# ✔ この方式のメリット（完全版ならでは）

### ✅ 1 回の API で完結

バリデーション → DB登録 を一度で実施。

### ✅ サーバー側ロジックが一箇所に集約

Validator だけ変更すれば MVC / API / WASM 全てに適用。

### ✅ フィールド単位エラー

Blazor の ValidationMessage と完全連動。

### ✅ DB チェック・外部 API チェックも簡単

非同期 Rules（MustAsync）が標準で対応。

### ✅ 業務ロジックとバリデーションの責務分離

Clean Architecture にも完全対応。

---

# 🐤 オプション（必要ならコード作ります！）

* FluentValidation の **カスタムバリデーションルールをモジュール化**
* **DI を使った Validator のテスト容易化**
* **登録成功時に Snackbar / Toast を表示する UI**
* **「更新」用に ID を含むモデルを検証する Validator**
* **国際化（i18n）に対応したエラーメッセージ管理**

---

必要であれば次はどれを作りますか？

👉 *「フィールドに複数エラーある場合どうする？」*
👉 *「複合モデル（住所・職歴など）に対するネスト検証」*
👉 *「クライアントと完全共通のバリデーションを作る構造」*

何でもどうぞ！ 😄
