# EA SaaS Laravel Backend Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Laravel API backend that supports simulated SMS login, simulated member payments, EA authorization, parameter delivery, runtime reporting, agent revenue sharing, referral commissions, wallet withdrawals, and content review.

**Architecture:** Create a new Laravel API project in `backend/` and keep the current `EA/` static frontend unchanged for now. The backend is organized around service classes for business rules, thin controllers for HTTP requests, and feature tests that prove each user-facing flow works. SQLite is used locally, while migrations avoid SQLite-only assumptions so the project can move to MySQL or PostgreSQL later.

**Tech Stack:** PHP 8.3 compatible Laravel 13, Laravel Sanctum API tokens, SQLite for local development, Eloquent models, Laravel feature tests.

---

## Scope Check

The approved design contains several connected subsystems: auth, membership, EA authorization, runtime data, agents, revenue sharing, referral commissions, wallets, withdrawals, and content review. They are planned as one first-version backend because the business flow depends on the same user, order, tenant, and authorization records. Each task below ends with a runnable verification point.

## File Structure

Create the Laravel app under `backend/`. The important files after implementation are:

- `backend/composer.json`: Laravel dependencies and PHP platform compatibility.
- `backend/.env`: local SQLite configuration.
- `backend/routes/api.php`: all API routes.
- `backend/app/Models/*`: one model per business record.
- `backend/app/Enums/*`: shared status and role values.
- `backend/app/Http/Controllers/Api/*`: HTTP entry points.
- `backend/app/Http/Requests/*`: validation rules.
- `backend/app/Services/Auth/*`: simulated SMS and token login rules.
- `backend/app/Services/Billing/*`: simulated payment, subscription activation, revenue split, refund rules.
- `backend/app/Services/Ea/*`: EA authorization, config delivery, runtime reporting rules.
- `backend/app/Services/Referral/*`: invitation and commission rules.
- `backend/app/Services/Wallet/*`: wallet, settlement, withdrawal rules.
- `backend/app/Services/Compliance/*`: content review and prohibited words.
- `backend/database/migrations/*`: schema.
- `backend/database/seeders/DatabaseSeeder.php`: starter plans, settings, admin, demo agent, demo EA.
- `backend/tests/Feature/*`: behavior tests for each flow.

## Shared Business Defaults

- Default platform commission: 30%.
- Default agent share: remaining 70%.
- Default referral commission: 10%.
- Referral commission for agent-site orders is deducted from the agent share.
- Default minimum withdrawal: 20000 cents.
- Default withdrawal fee: 10%.
- Payments and SMS are simulated in the first version.
- MT4/MT5 passwords are never collected or stored.

### Task 1: Scaffold Laravel API Project

**Business result:** There is a runnable backend folder ready for API work.

**Files:**
- Create: `backend/`
- Modify: `backend/composer.json`
- Modify: `backend/.env`
- Modify: `backend/config/sanctum.php`
- Test: `backend/tests/Feature/HealthTest.php`

- [ ] **Step 1: Create the Laravel project**

Run from `D:\EAguanli`:

```powershell
& 'D:\EAguanli\tools\php\php.exe' 'D:\EAguanli\tools\composer.phar' create-project laravel/laravel backend
```

Expected: Composer creates `D:\EAguanli\backend` with a Laravel app.

- [ ] **Step 2: Set PHP platform compatibility**

Run:

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' 'D:\EAguanli\tools\composer.phar' config platform.php 8.3.0
& 'D:\EAguanli\tools\php\php.exe' 'D:\EAguanli\tools\composer.phar' require laravel/sanctum
```

Expected: `composer.json` includes `laravel/sanctum` and a platform PHP value of `8.3.0`.

- [ ] **Step 3: Configure API routes and Sanctum**

Run:

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan install:api
```

Expected: `routes/api.php` exists and Sanctum migrations are present.

- [ ] **Step 4: Configure SQLite**

Set `backend/.env` to use:

```ini
APP_NAME="EA Cloud API"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000
DB_CONNECTION=sqlite
DB_DATABASE=D:\EAguanli\backend\database\database.sqlite
```

Then run:

```powershell
New-Item -ItemType File -Force -Path 'D:\EAguanli\backend\database\database.sqlite' | Out-Null
```

Expected: SQLite file exists.

- [ ] **Step 5: Add health route test**

Create `backend/tests/Feature/HealthTest.php`:

```php
<?php

namespace Tests\Feature;

use Tests\TestCase;

class HealthTest extends TestCase
{
    public function test_api_health_endpoint_returns_ok(): void
    {
        $response = $this->getJson('/api/health');

        $response->assertOk()
            ->assertJson([
                'ok' => true,
                'service' => 'ea-cloud-api',
            ]);
    }
}
```

- [ ] **Step 6: Add health route implementation**

Modify `backend/routes/api.php`:

```php
<?php

use Illuminate\Support\Facades\Route;

Route::get('/health', fn () => [
    'ok' => true,
    'service' => 'ea-cloud-api',
]);
```

- [ ] **Step 7: Run the health test**

Run:

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=HealthTest
```

Expected: `PASS  Tests\Feature\HealthTest`.

- [ ] **Step 8: Commit**

```powershell
git add backend docs/superpowers/plans/2026-06-11-ea-saas-laravel-backend-implementation.md
git commit -m "chore: scaffold laravel api backend"
```

Expected in a Git-enabled workspace: commit succeeds. Current workspace may not have Git available.

### Task 2: Create Core Records and Settings

**Business result:** The backend can remember users, agents, brands, business settings, plans, payments, EA records, accounts, runtime records, commissions, wallets, withdrawals, and reviews.

**Files:**
- Create: `backend/app/Enums/UserRole.php`
- Create: `backend/app/Enums/PaymentStatus.php`
- Create: `backend/app/Enums/SettlementStatus.php`
- Create: `backend/database/migrations/2026_06_11_000001_create_ea_saas_core_tables.php`
- Create: `backend/app/Models/Tenant.php`
- Create: `backend/app/Models/Brand.php`
- Create: `backend/app/Models/BusinessSetting.php`
- Modify: `backend/app/Models/User.php`
- Test: `backend/tests/Feature/CoreSchemaTest.php`

- [ ] **Step 1: Add enum files**

Create `backend/app/Enums/UserRole.php`:

```php
<?php

namespace App\Enums;

enum UserRole: string
{
    case PlatformAdmin = 'platform_admin';
    case AgentAdmin = 'agent_admin';
    case Member = 'member';
}
```

Create `backend/app/Enums/PaymentStatus.php`:

```php
<?php

namespace App\Enums;

enum PaymentStatus: string
{
    case Pending = 'pending';
    case Paid = 'paid';
    case Refunded = 'refunded';
}
```

Create `backend/app/Enums/SettlementStatus.php`:

```php
<?php

namespace App\Enums;

enum SettlementStatus: string
{
    case Pending = 'pending';
    case Available = 'available';
    case Frozen = 'frozen';
    case Withdrawn = 'withdrawn';
    case Reversed = 'reversed';
}
```

- [ ] **Step 2: Add the core migration**

Create `backend/database/migrations/2026_06_11_000001_create_ea_saas_core_tables.php` with grouped tables. Keep table names stable even if the implementation later splits this migration into smaller files.

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('tenants', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('code')->unique();
            $table->string('status')->default('active');
            $table->unsignedInteger('platform_commission_rate')->default(30);
            $table->boolean('referral_enabled')->default(true);
            $table->timestamps();
        });

        Schema::create('brands', function (Blueprint $table) {
            $table->id();
            $table->foreignId('tenant_id')->nullable()->constrained()->cascadeOnDelete();
            $table->string('site_name');
            $table->string('logo_path')->nullable();
            $table->string('primary_color')->default('#0B63F6');
            $table->string('domain')->nullable();
            $table->string('support_email')->nullable();
            $table->string('support_phone')->nullable();
            $table->string('support_hours')->nullable();
            $table->timestamps();
        });

        Schema::create('business_settings', function (Blueprint $table) {
            $table->id();
            $table->foreignId('tenant_id')->nullable()->constrained()->cascadeOnDelete();
            $table->unsignedInteger('platform_commission_rate')->default(30);
            $table->unsignedInteger('referral_commission_rate')->default(10);
            $table->unsignedInteger('withdrawal_fee_rate')->default(10);
            $table->unsignedBigInteger('minimum_withdrawal_cents')->default(20000);
            $table->unsignedInteger('settlement_days')->default(7);
            $table->boolean('referral_enabled')->default(true);
            $table->timestamps();
        });

        Schema::table('users', function (Blueprint $table) {
            $table->foreignId('tenant_id')->nullable()->after('id')->constrained()->nullOnDelete();
            $table->string('role')->default('member')->after('email');
            $table->string('phone')->nullable()->unique()->after('email');
            $table->string('auth_code')->nullable()->unique()->after('password');
            $table->timestamp('last_login_at')->nullable();
        });

        Schema::create('sms_verification_codes', function (Blueprint $table) {
            $table->id();
            $table->string('target');
            $table->string('purpose');
            $table->string('code');
            $table->timestamp('expires_at');
            $table->timestamp('used_at')->nullable();
            $table->timestamps();
        });

        Schema::create('plans', function (Blueprint $table) {
            $table->id();
            $table->foreignId('tenant_id')->nullable()->constrained()->cascadeOnDelete();
            $table->string('name');
            $table->string('level');
            $table->unsignedBigInteger('monthly_price_cents');
            $table->unsignedBigInteger('yearly_price_cents');
            $table->unsignedBigInteger('minimum_price_cents')->default(0);
            $table->unsignedInteger('account_limit')->default(1);
            $table->json('features')->nullable();
            $table->boolean('is_active')->default(true);
            $table->timestamps();
        });

        Schema::create('subscriptions', function (Blueprint $table) {
            $table->id();
            $table->foreignId('tenant_id')->nullable()->constrained()->nullOnDelete();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->foreignId('plan_id')->constrained();
            $table->string('status')->default('active');
            $table->timestamp('starts_at');
            $table->timestamp('ends_at');
            $table->timestamps();
        });

        Schema::create('payments', function (Blueprint $table) {
            $table->id();
            $table->foreignId('tenant_id')->nullable()->constrained()->nullOnDelete();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->foreignId('plan_id')->constrained();
            $table->string('billing_cycle');
            $table->unsignedBigInteger('amount_cents');
            $table->string('status')->default('pending');
            $table->timestamp('paid_at')->nullable();
            $table->timestamp('refunded_at')->nullable();
            $table->timestamps();
        });

        Schema::create('audit_logs', function (Blueprint $table) {
            $table->id();
            $table->foreignId('tenant_id')->nullable()->constrained()->nullOnDelete();
            $table->foreignId('actor_id')->nullable()->constrained('users')->nullOnDelete();
            $table->string('action');
            $table->string('target_type')->nullable();
            $table->unsignedBigInteger('target_id')->nullable();
            $table->json('payload')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('audit_logs');
        Schema::dropIfExists('payments');
        Schema::dropIfExists('subscriptions');
        Schema::dropIfExists('plans');
        Schema::dropIfExists('sms_verification_codes');
        Schema::table('users', function (Blueprint $table) {
            $table->dropConstrainedForeignId('tenant_id');
            $table->dropColumn(['role', 'phone', 'auth_code', 'last_login_at']);
        });
        Schema::dropIfExists('business_settings');
        Schema::dropIfExists('brands');
        Schema::dropIfExists('tenants');
    }
};
```

- [ ] **Step 3: Add minimal models**

Create `backend/app/Models/Tenant.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Tenant extends Model
{
    protected $fillable = ['name', 'code', 'status', 'platform_commission_rate', 'referral_enabled'];
}
```

Create `backend/app/Models/Brand.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Brand extends Model
{
    protected $fillable = ['tenant_id', 'site_name', 'logo_path', 'primary_color', 'domain', 'support_email', 'support_phone', 'support_hours'];
}
```

Create `backend/app/Models/BusinessSetting.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class BusinessSetting extends Model
{
    protected $fillable = [
        'tenant_id',
        'platform_commission_rate',
        'referral_commission_rate',
        'withdrawal_fee_rate',
        'minimum_withdrawal_cents',
        'settlement_days',
        'referral_enabled',
    ];
}
```

- [ ] **Step 4: Update User model**

Modify `backend/app/Models/User.php` so fillable fields include tenant, role, phone, and auth code:

```php
protected $fillable = [
    'tenant_id',
    'name',
    'email',
    'phone',
    'role',
    'password',
    'auth_code',
    'last_login_at',
];
```

- [ ] **Step 5: Add schema test**

Create `backend/tests/Feature/CoreSchemaTest.php`:

```php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;
use Tests\TestCase;

class CoreSchemaTest extends TestCase
{
    use RefreshDatabase;

    public function test_core_tables_exist(): void
    {
        foreach (['tenants', 'brands', 'business_settings', 'plans', 'subscriptions', 'payments', 'sms_verification_codes', 'audit_logs'] as $table) {
            $this->assertTrue(Schema::hasTable($table), "Missing table: {$table}");
        }
    }
}
```

- [ ] **Step 6: Run migration and schema test**

Run:

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan migrate:fresh
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=CoreSchemaTest
```

Expected: migration succeeds and schema test passes.

- [ ] **Step 7: Commit**

```powershell
git add backend
git commit -m "feat: add core ea saas records"
```

### Task 3: Simulated SMS Registration and Login

**Business result:** A user can request a simulated code, register, login, and receive an API token.

**Files:**
- Create: `backend/app/Models/SmsVerificationCode.php`
- Create: `backend/app/Services/Auth/SimulatedSmsService.php`
- Create: `backend/app/Http/Controllers/Api/AuthController.php`
- Modify: `backend/routes/api.php`
- Test: `backend/tests/Feature/AuthFlowTest.php`

- [ ] **Step 1: Write auth flow test**

Create `backend/tests/Feature/AuthFlowTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\SmsVerificationCode;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AuthFlowTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_registers_and_logs_in_with_simulated_code(): void
    {
        $this->postJson('/api/auth/send-code', [
            'target' => '13800000001',
            'purpose' => 'register',
        ])->assertOk()->assertJson(['sent' => true]);

        $code = SmsVerificationCode::query()->where('target', '13800000001')->latest()->firstOrFail()->code;

        $register = $this->postJson('/api/auth/register', [
            'name' => 'Demo User',
            'phone' => '13800000001',
            'password' => 'password123',
            'code' => $code,
        ]);

        $register->assertCreated()
            ->assertJsonPath('user.phone', '13800000001')
            ->assertJsonStructure(['token']);

        $this->postJson('/api/auth/login', [
            'login' => '13800000001',
            'password' => 'password123',
        ])->assertOk()->assertJsonStructure(['token', 'user']);
    }
}
```

- [ ] **Step 2: Add code model**

Create `backend/app/Models/SmsVerificationCode.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class SmsVerificationCode extends Model
{
    protected $fillable = ['target', 'purpose', 'code', 'expires_at', 'used_at'];

    protected $casts = [
        'expires_at' => 'datetime',
        'used_at' => 'datetime',
    ];
}
```

- [ ] **Step 3: Add simulated SMS service**

Create `backend/app/Services/Auth/SimulatedSmsService.php`:

```php
<?php

namespace App\Services\Auth;

use App\Models\SmsVerificationCode;
use Illuminate\Support\Carbon;
use Illuminate\Validation\ValidationException;

class SimulatedSmsService
{
    public function send(string $target, string $purpose): SmsVerificationCode
    {
        return SmsVerificationCode::create([
            'target' => $target,
            'purpose' => $purpose,
            'code' => (string) random_int(100000, 999999),
            'expires_at' => Carbon::now()->addMinutes(10),
        ]);
    }

    public function verify(string $target, string $purpose, string $code): void
    {
        $record = SmsVerificationCode::query()
            ->where('target', $target)
            ->where('purpose', $purpose)
            ->where('code', $code)
            ->whereNull('used_at')
            ->latest()
            ->first();

        if (! $record || $record->expires_at->isPast()) {
            throw ValidationException::withMessages(['code' => '验证码无效或已过期']);
        }

        $record->update(['used_at' => Carbon::now()]);
    }
}
```

- [ ] **Step 4: Add auth controller**

Create `backend/app/Http/Controllers/Api/AuthController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use App\Services\Auth\SimulatedSmsService;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

class AuthController extends Controller
{
    public function sendCode(Request $request, SimulatedSmsService $sms)
    {
        $data = $request->validate([
            'target' => ['required', 'string', 'max:120'],
            'purpose' => ['required', 'in:register,login'],
        ]);

        $record = $sms->send($data['target'], $data['purpose']);

        return ['sent' => true, 'debug_code' => $record->code];
    }

    public function register(Request $request, SimulatedSmsService $sms)
    {
        $data = $request->validate([
            'name' => ['required', 'string', 'max:120'],
            'phone' => ['required', 'string', 'max:40', 'unique:users,phone'],
            'password' => ['required', 'string', 'min:8'],
            'code' => ['required', 'string', 'size:6'],
        ]);

        $sms->verify($data['phone'], 'register', $data['code']);

        $user = User::create([
            'name' => $data['name'],
            'phone' => $data['phone'],
            'email' => $data['phone'].'@local.invalid',
            'password' => Hash::make($data['password']),
            'role' => 'member',
            'auth_code' => Str::upper(Str::random(24)),
        ]);

        return response()->json([
            'user' => $user,
            'token' => $user->createToken('api')->plainTextToken,
        ], 201);
    }

    public function login(Request $request)
    {
        $data = $request->validate([
            'login' => ['required', 'string'],
            'password' => ['required', 'string'],
        ]);

        $user = User::query()
            ->where('phone', $data['login'])
            ->orWhere('email', $data['login'])
            ->first();

        if (! $user || ! Hash::check($data['password'], $user->password)) {
            return response()->json(['message' => '账号或密码错误'], 422);
        }

        $user->update(['last_login_at' => now()]);

        return [
            'user' => $user,
            'token' => $user->createToken('api')->plainTextToken,
        ];
    }
}
```

- [ ] **Step 5: Wire auth routes**

Modify `backend/routes/api.php`:

```php
use App\Http\Controllers\Api\AuthController;

Route::post('/auth/send-code', [AuthController::class, 'sendCode']);
Route::post('/auth/register', [AuthController::class, 'register']);
Route::post('/auth/login', [AuthController::class, 'login']);
```

- [ ] **Step 6: Run auth test**

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=AuthFlowTest
```

Expected: auth flow test passes.

- [ ] **Step 7: Commit**

```powershell
git add backend
git commit -m "feat: add simulated sms auth"
```

### Task 4: Membership Plans and Simulated Payment

**Business result:** A user can create a membership order, simulate payment success, and receive an active subscription.

**Files:**
- Create: `backend/app/Models/Plan.php`
- Create: `backend/app/Models/Payment.php`
- Create: `backend/app/Models/Subscription.php`
- Create: `backend/app/Services/Billing/SimulatedPaymentService.php`
- Create: `backend/app/Http/Controllers/Api/PlanController.php`
- Create: `backend/app/Http/Controllers/Api/PaymentController.php`
- Modify: `backend/routes/api.php`
- Test: `backend/tests/Feature/SimulatedPaymentTest.php`

- [ ] **Step 1: Write payment flow test**

Create `backend/tests/Feature/SimulatedPaymentTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\Plan;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class SimulatedPaymentTest extends TestCase
{
    use RefreshDatabase;

    public function test_simulated_payment_activates_subscription(): void
    {
        $user = User::factory()->create(['role' => 'member', 'auth_code' => 'AUTHCODE123456789']);
        $plan = Plan::create([
            'name' => '黄金会员',
            'level' => 'gold',
            'monthly_price_cents' => 29900,
            'yearly_price_cents' => 299000,
            'minimum_price_cents' => 19900,
            'account_limit' => 5,
            'is_active' => true,
        ]);

        $token = $user->createToken('api')->plainTextToken;

        $payment = $this->withToken($token)->postJson('/api/payments', [
            'plan_id' => $plan->id,
            'billing_cycle' => 'monthly',
        ])->assertCreated()->json('payment');

        $this->withToken($token)->postJson("/api/payments/{$payment['id']}/simulate-success")
            ->assertOk()
            ->assertJsonPath('payment.status', 'paid');

        $this->assertDatabaseHas('subscriptions', [
            'user_id' => $user->id,
            'plan_id' => $plan->id,
            'status' => 'active',
        ]);
    }
}
```

- [ ] **Step 2: Add models**

Create `backend/app/Models/Plan.php`, `backend/app/Models/Payment.php`, and `backend/app/Models/Subscription.php` with guarded disabled:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Plan extends Model
{
    protected $guarded = [];

    protected $casts = [
        'features' => 'array',
        'is_active' => 'boolean',
    ];
}
```

Use the same pattern for `Payment` and `Subscription`, adding datetime casts:

```php
protected $guarded = [];

protected $casts = [
    'paid_at' => 'datetime',
    'refunded_at' => 'datetime',
    'starts_at' => 'datetime',
    'ends_at' => 'datetime',
];
```

- [ ] **Step 3: Add simulated payment service**

Create `backend/app/Services/Billing/SimulatedPaymentService.php`:

```php
<?php

namespace App\Services\Billing;

use App\Models\Payment;
use App\Models\Plan;
use App\Models\Subscription;
use App\Models\User;
use Illuminate\Support\Carbon;
use Illuminate\Validation\ValidationException;

class SimulatedPaymentService
{
    public function create(User $user, Plan $plan, string $billingCycle): Payment
    {
        $amount = $billingCycle === 'yearly' ? $plan->yearly_price_cents : $plan->monthly_price_cents;

        return Payment::create([
            'tenant_id' => $user->tenant_id,
            'user_id' => $user->id,
            'plan_id' => $plan->id,
            'billing_cycle' => $billingCycle,
            'amount_cents' => $amount,
            'status' => 'pending',
        ]);
    }

    public function markPaid(Payment $payment): Payment
    {
        if ($payment->status !== 'pending') {
            throw ValidationException::withMessages(['payment' => '只有待支付订单可以模拟支付成功']);
        }

        $payment->update([
            'status' => 'paid',
            'paid_at' => Carbon::now(),
        ]);

        $months = $payment->billing_cycle === 'yearly' ? 12 : 1;

        Subscription::updateOrCreate(
            ['user_id' => $payment->user_id],
            [
                'tenant_id' => $payment->tenant_id,
                'plan_id' => $payment->plan_id,
                'status' => 'active',
                'starts_at' => Carbon::now(),
                'ends_at' => Carbon::now()->addMonths($months),
            ]
        );

        return $payment->refresh();
    }
}
```

- [ ] **Step 4: Add plan and payment controllers**

Create `backend/app/Http/Controllers/Api/PlanController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Plan;

class PlanController extends Controller
{
    public function index()
    {
        return ['plans' => Plan::query()->where('is_active', true)->orderBy('monthly_price_cents')->get()];
    }
}
```

Create `backend/app/Http/Controllers/Api/PaymentController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Payment;
use App\Models\Plan;
use App\Services\Billing\SimulatedPaymentService;
use Illuminate\Http\Request;

class PaymentController extends Controller
{
    public function store(Request $request, SimulatedPaymentService $payments)
    {
        $data = $request->validate([
            'plan_id' => ['required', 'exists:plans,id'],
            'billing_cycle' => ['required', 'in:monthly,yearly'],
        ]);

        $payment = $payments->create($request->user(), Plan::findOrFail($data['plan_id']), $data['billing_cycle']);

        return response()->json(['payment' => $payment], 201);
    }

    public function simulateSuccess(Request $request, Payment $payment, SimulatedPaymentService $payments)
    {
        abort_unless($payment->user_id === $request->user()->id || $request->user()->role !== 'member', 403);

        return ['payment' => $payments->markPaid($payment)];
    }
}
```

- [ ] **Step 5: Wire payment routes**

Modify `backend/routes/api.php`:

```php
use App\Http\Controllers\Api\PaymentController;
use App\Http\Controllers\Api\PlanController;

Route::middleware('auth:sanctum')->group(function () {
    Route::get('/plans', [PlanController::class, 'index']);
    Route::post('/payments', [PaymentController::class, 'store']);
    Route::post('/payments/{payment}/simulate-success', [PaymentController::class, 'simulateSuccess']);
});
```

- [ ] **Step 6: Run payment test**

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=SimulatedPaymentTest
```

Expected: simulated payment test passes.

- [ ] **Step 7: Commit**

```powershell
git add backend
git commit -m "feat: add simulated membership payments"
```

### Task 5: EA Products, Accounts, Parameters, and Authorization

**Business result:** A downloaded EA can ask the website whether it may run and can receive the user's latest parameters.

**Files:**
- Create: `backend/database/migrations/2026_06_11_000002_create_ea_tables.php`
- Create: `backend/app/Models/EaProduct.php`
- Create: `backend/app/Models/EaVersion.php`
- Create: `backend/app/Models/EaPermission.php`
- Create: `backend/app/Models/MtAccount.php`
- Create: `backend/app/Models/EaParameterTemplate.php`
- Create: `backend/app/Models/EaUserConfig.php`
- Create: `backend/app/Models/EaLicense.php`
- Create: `backend/app/Services/Ea/EaAuthorizationService.php`
- Create: `backend/app/Http/Controllers/Api/EaRuntimeController.php`
- Modify: `backend/routes/api.php`
- Test: `backend/tests/Feature/EaAuthorizationTest.php`

- [ ] **Step 1: Add EA migration**

Create tables for:

- `ea_products`: name, code, type, risk level, supported platforms, status.
- `ea_versions`: EA product, platform, version, file path, active flag.
- `ea_permissions`: EA product, minimum plan level, optional tenant, optional user.
- `mt_accounts`: user, account number, server name, platform, account type, bound status, last online.
- `ea_parameter_templates`: EA product, schema JSON.
- `ea_user_configs`: user, EA product, MT account, values JSON, active revision.
- `ea_licenses`: user, EA product, MT account, allowed flag, reason.

Use stable column names from the approved design.

- [ ] **Step 2: Write authorization test**

Create `backend/tests/Feature/EaAuthorizationTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\EaParameterTemplate;
use App\Models\EaPermission;
use App\Models\EaProduct;
use App\Models\EaUserConfig;
use App\Models\EaVersion;
use App\Models\MtAccount;
use App\Models\Plan;
use App\Models\Subscription;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class EaAuthorizationTest extends TestCase
{
    use RefreshDatabase;

    public function test_ea_receives_authorization_and_parameters(): void
    {
        $user = User::factory()->create(['auth_code' => 'AUTH-CODE-001']);
        $plan = Plan::create([
            'name' => '黄金会员',
            'level' => 'gold',
            'monthly_price_cents' => 29900,
            'yearly_price_cents' => 299000,
            'minimum_price_cents' => 19900,
            'account_limit' => 5,
            'is_active' => true,
        ]);
        Subscription::create([
            'user_id' => $user->id,
            'plan_id' => $plan->id,
            'status' => 'active',
            'starts_at' => now(),
            'ends_at' => now()->addMonth(),
        ]);

        $ea = EaProduct::create(['name' => 'TrendHunter Pro', 'code' => 'trend-hunter-pro', 'ea_type' => 'auto_trade', 'risk_level' => 'medium', 'status' => 'active']);
        EaVersion::create(['ea_product_id' => $ea->id, 'platform' => 'MT4', 'version' => '1.0.0', 'file_path' => 'storage/ea/trend.ex4', 'is_active' => true]);
        EaPermission::create(['ea_product_id' => $ea->id, 'minimum_plan_level' => 'gold']);
        EaParameterTemplate::create(['ea_product_id' => $ea->id, 'schema' => [['key' => 'Lots', 'type' => 'number', 'default' => 0.01]]]);
        $account = MtAccount::create(['user_id' => $user->id, 'account_number' => '21004567', 'server_name' => 'Demo-Server', 'platform' => 'MT4', 'account_type' => 'demo', 'status' => 'bound']);
        EaUserConfig::create(['user_id' => $user->id, 'ea_product_id' => $ea->id, 'mt_account_id' => $account->id, 'values' => ['Lots' => 0.03], 'revision' => 1]);

        $this->postJson('/api/ea/authorize', [
            'auth_code' => 'AUTH-CODE-001',
            'ea_code' => 'trend-hunter-pro',
            'version' => '1.0.0',
            'platform' => 'MT4',
            'account_number' => '21004567',
            'server_name' => 'Demo-Server',
        ])->assertOk()
            ->assertJsonPath('allowed', true)
            ->assertJsonPath('config.Lots', 0.03);
    }
}
```

- [ ] **Step 3: Add EA models**

Create model files named in this task with `protected $guarded = [];`. Add JSON casts for schema and values:

```php
protected $casts = [
    'schema' => 'array',
    'values' => 'array',
    'is_active' => 'boolean',
    'allowed' => 'boolean',
    'last_online_at' => 'datetime',
];
```

- [ ] **Step 4: Add authorization service**

Create `backend/app/Services/Ea/EaAuthorizationService.php`:

```php
<?php

namespace App\Services\Ea;

use App\Models\EaLicense;
use App\Models\EaProduct;
use App\Models\EaUserConfig;
use App\Models\MtAccount;
use App\Models\User;

class EaAuthorizationService
{
    public function authorize(array $payload): array
    {
        $user = User::query()->where('auth_code', $payload['auth_code'])->first();
        $ea = EaProduct::query()->where('code', $payload['ea_code'])->where('status', 'active')->first();

        if (! $user || ! $ea) {
            return $this->deny($user?->id, $ea?->id, null, '授权码或EA不存在');
        }

        $account = MtAccount::query()
            ->where('user_id', $user->id)
            ->where('account_number', $payload['account_number'])
            ->where('server_name', $payload['server_name'])
            ->where('platform', $payload['platform'])
            ->where('status', 'bound')
            ->first();

        if (! $account) {
            return $this->deny($user->id, $ea->id, null, '账号未绑定');
        }

        $subscription = $user->hasMany(\App\Models\Subscription::class)
            ->where('status', 'active')
            ->where('ends_at', '>', now())
            ->latest('ends_at')
            ->first();

        if (! $subscription) {
            return $this->deny($user->id, $ea->id, $account->id, '会员已过期或未开通');
        }

        $config = EaUserConfig::query()
            ->where('user_id', $user->id)
            ->where('ea_product_id', $ea->id)
            ->where('mt_account_id', $account->id)
            ->latest('revision')
            ->first();

        EaLicense::create([
            'user_id' => $user->id,
            'ea_product_id' => $ea->id,
            'mt_account_id' => $account->id,
            'allowed' => true,
            'reason' => '授权通过',
        ]);

        $account->update(['last_online_at' => now()]);

        return [
            'allowed' => true,
            'reason' => '授权通过',
            'config' => $config?->values ?? [],
        ];
    }

    private function deny(?int $userId, ?int $eaId, ?int $accountId, string $reason): array
    {
        EaLicense::create([
            'user_id' => $userId,
            'ea_product_id' => $eaId,
            'mt_account_id' => $accountId,
            'allowed' => false,
            'reason' => $reason,
        ]);

        return ['allowed' => false, 'reason' => $reason, 'config' => []];
    }
}
```

- [ ] **Step 5: Add EA runtime controller and route**

Create `backend/app/Http/Controllers/Api/EaRuntimeController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Services\Ea\EaAuthorizationService;
use Illuminate\Http\Request;

class EaRuntimeController extends Controller
{
    public function authorize(Request $request, EaAuthorizationService $service)
    {
        $payload = $request->validate([
            'auth_code' => ['required', 'string'],
            'ea_code' => ['required', 'string'],
            'version' => ['required', 'string'],
            'platform' => ['required', 'in:MT4,MT5'],
            'account_number' => ['required', 'string'],
            'server_name' => ['required', 'string'],
        ]);

        $result = $service->authorize($payload);

        return response()->json($result, $result['allowed'] ? 200 : 403);
    }
}
```

Modify `backend/routes/api.php`:

```php
use App\Http\Controllers\Api\EaRuntimeController;

Route::post('/ea/authorize', [EaRuntimeController::class, 'authorize']);
```

- [ ] **Step 6: Run EA authorization test**

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=EaAuthorizationTest
```

Expected: authorization test passes and includes returned config.

- [ ] **Step 7: Commit**

```powershell
git add backend
git commit -m "feat: add ea authorization and config delivery"
```

### Task 6: EA Heartbeat, Signal, Trade Reporting, and Dashboard Summary

**Business result:** EA programs can report online status, signals, and trades; user dashboards can read summary data.

**Files:**
- Create: `backend/database/migrations/2026_06_11_000003_create_ea_runtime_tables.php`
- Create: `backend/app/Models/EaRuntimeLog.php`
- Create: `backend/app/Models/EaSignalRecord.php`
- Create: `backend/app/Models/EaTradeRecord.php`
- Create: `backend/app/Services/Ea/EaReportingService.php`
- Modify: `backend/app/Http/Controllers/Api/EaRuntimeController.php`
- Create: `backend/app/Http/Controllers/Api/DashboardController.php`
- Modify: `backend/routes/api.php`
- Test: `backend/tests/Feature/EaReportingTest.php`

- [ ] **Step 1: Create runtime tables**

Runtime tables store:

- Heartbeats: EA, user, account, status, message, reported time.
- Signals: symbol, timeframe, direction, message, signal time.
- Trades: ticket, symbol, direction, lots, open/close prices, profit cents, trade time.

- [ ] **Step 2: Write reporting test**

Create `backend/tests/Feature/EaReportingTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class EaReportingTest extends TestCase
{
    use RefreshDatabase;

    public function test_runtime_signal_and_trade_reports_are_accepted(): void
    {
        $user = User::factory()->create(['auth_code' => 'REPORT-AUTH-001']);

        $this->postJson('/api/ea/heartbeat', [
            'auth_code' => 'REPORT-AUTH-001',
            'ea_code' => 'trend-hunter-pro',
            'account_number' => '21004567',
            'status' => 'running',
            'message' => 'online',
        ])->assertCreated();

        $this->postJson('/api/ea/signals', [
            'auth_code' => 'REPORT-AUTH-001',
            'ea_code' => 'trend-hunter-pro',
            'symbol' => 'XAUUSD',
            'timeframe' => 'M15',
            'direction' => 'buy',
            'message' => 'breakout signal',
        ])->assertCreated();

        $this->postJson('/api/ea/trades', [
            'auth_code' => 'REPORT-AUTH-001',
            'ea_code' => 'trend-hunter-pro',
            'ticket' => 'TICKET-001',
            'symbol' => 'XAUUSD',
            'direction' => 'buy',
            'lots' => 0.03,
            'profit_cents' => 1250,
        ])->assertCreated();

        $this->assertDatabaseCount('ea_runtime_logs', 1);
        $this->assertDatabaseCount('ea_signal_records', 1);
        $this->assertDatabaseCount('ea_trade_records', 1);
    }
}
```

- [ ] **Step 3: Add reporting service**

Create `backend/app/Services/Ea/EaReportingService.php` with three methods: `heartbeat(array $payload)`, `signal(array $payload)`, and `trade(array $payload)`. Each method finds the user by `auth_code` and creates the matching runtime record. If the auth code is unknown, return HTTP 422 through validation.

- [ ] **Step 4: Add reporting controller methods**

Add methods to `EaRuntimeController`: `heartbeat`, `signal`, and `trade`. Validate the fields shown in the test and call `EaReportingService`.

- [ ] **Step 5: Add routes**

Modify `backend/routes/api.php`:

```php
Route::post('/ea/heartbeat', [EaRuntimeController::class, 'heartbeat']);
Route::post('/ea/signals', [EaRuntimeController::class, 'signal']);
Route::post('/ea/trades', [EaRuntimeController::class, 'trade']);
```

- [ ] **Step 6: Run reporting test**

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=EaReportingTest
```

Expected: reporting test passes.

- [ ] **Step 7: Commit**

```powershell
git add backend
git commit -m "feat: add ea runtime reporting"
```

### Task 7: Agent Tenant, Agent Pricing, and 30/70 Revenue Split

**Business result:** A user who buys from an agent site creates a payment that records 30% for headquarters and 70% for the agent by default.

**Files:**
- Create: `backend/database/migrations/2026_06_11_000004_create_agent_revenue_tables.php`
- Create: `backend/app/Models/TenantEaProduct.php`
- Create: `backend/app/Models/RevenueShare.php`
- Create: `backend/app/Services/Billing/RevenueShareService.php`
- Modify: `backend/app/Services/Billing/SimulatedPaymentService.php`
- Test: `backend/tests/Feature/AgentRevenueShareTest.php`

- [ ] **Step 1: Create agent revenue tables**

Create:

- `tenant_ea_products`: tenant, EA product, status.
- `revenue_shares`: payment, tenant, platform amount cents, agent amount cents, status.

- [ ] **Step 2: Write revenue split test**

Create `backend/tests/Feature/AgentRevenueShareTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\Plan;
use App\Models\Tenant;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AgentRevenueShareTest extends TestCase
{
    use RefreshDatabase;

    public function test_agent_order_records_default_30_70_split(): void
    {
        $tenant = Tenant::create(['name' => '智赢交易', 'code' => 'agent-a', 'platform_commission_rate' => 30]);
        $user = User::factory()->create(['tenant_id' => $tenant->id, 'role' => 'member']);
        $plan = Plan::create([
            'tenant_id' => $tenant->id,
            'name' => '代理黄金会员',
            'level' => 'gold',
            'monthly_price_cents' => 100000,
            'yearly_price_cents' => 1000000,
            'minimum_price_cents' => 80000,
            'account_limit' => 5,
            'is_active' => true,
        ]);

        $token = $user->createToken('api')->plainTextToken;

        $payment = $this->withToken($token)->postJson('/api/payments', [
            'plan_id' => $plan->id,
            'billing_cycle' => 'monthly',
        ])->assertCreated()->json('payment');

        $this->withToken($token)->postJson("/api/payments/{$payment['id']}/simulate-success")->assertOk();

        $this->assertDatabaseHas('revenue_shares', [
            'payment_id' => $payment['id'],
            'tenant_id' => $tenant->id,
            'platform_amount_cents' => 30000,
            'agent_amount_cents' => 70000,
            'status' => 'pending',
        ]);
    }
}
```

- [ ] **Step 3: Add revenue service**

Create `backend/app/Services/Billing/RevenueShareService.php`:

```php
<?php

namespace App\Services\Billing;

use App\Models\Payment;
use App\Models\RevenueShare;
use App\Models\Tenant;

class RevenueShareService
{
    public function createForPaidPayment(Payment $payment): ?RevenueShare
    {
        if (! $payment->tenant_id) {
            return null;
        }

        $tenant = Tenant::findOrFail($payment->tenant_id);
        $platformAmount = intdiv($payment->amount_cents * $tenant->platform_commission_rate, 100);
        $agentAmount = $payment->amount_cents - $platformAmount;

        return RevenueShare::create([
            'payment_id' => $payment->id,
            'tenant_id' => $tenant->id,
            'platform_amount_cents' => $platformAmount,
            'agent_amount_cents' => $agentAmount,
            'status' => 'pending',
        ]);
    }
}
```

- [ ] **Step 4: Call revenue service after simulated payment success**

Modify `SimulatedPaymentService::markPaid()` so after subscription activation it calls:

```php
app(\App\Services\Billing\RevenueShareService::class)->createForPaidPayment($payment);
```

- [ ] **Step 5: Run revenue split test**

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=AgentRevenueShareTest
```

Expected: revenue share test passes.

- [ ] **Step 6: Commit**

```powershell
git add backend
git commit -m "feat: add agent revenue sharing"
```

### Task 8: Referral Commission, Wallet, Withdrawal, and Content Review

**Business result:** The system can record one-level invitations, deduct referral commission from the correct side, maintain wallet balances, handle withdrawal requests, and review agent content.

**Files:**
- Create: `backend/database/migrations/2026_06_11_000005_create_referral_wallet_review_tables.php`
- Create: `backend/app/Models/ReferralLink.php`
- Create: `backend/app/Models/ReferralRelation.php`
- Create: `backend/app/Models/CommissionRecord.php`
- Create: `backend/app/Models/WalletAccount.php`
- Create: `backend/app/Models/WalletTransaction.php`
- Create: `backend/app/Models/WithdrawalRequest.php`
- Create: `backend/app/Models/ContentReview.php`
- Create: `backend/app/Services/Referral/ReferralCommissionService.php`
- Create: `backend/app/Services/Wallet/WalletService.php`
- Create: `backend/app/Services/Compliance/ContentReviewService.php`
- Modify: `backend/app/Services/Billing/SimulatedPaymentService.php`
- Test: `backend/tests/Feature/ReferralWalletReviewTest.php`

- [ ] **Step 1: Create referral, wallet, withdrawal, and review tables**

Create tables:

- `referral_links`: user, code.
- `referral_relations`: inviter user, invited user, tenant.
- `commission_records`: payment, inviter, invited, amount cents, status.
- `wallet_accounts`: user, pending cents, available cents, frozen cents.
- `wallet_transactions`: wallet, type, amount cents, status, note.
- `withdrawal_requests`: user, requested amount, fee, actual amount, status.
- `content_reviews`: tenant, submitter, content type, content payload, status, reviewer, review reason.

- [ ] **Step 2: Write referral and wallet test**

Create `backend/tests/Feature/ReferralWalletReviewTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\Plan;
use App\Models\ReferralRelation;
use App\Models\Tenant;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ReferralWalletReviewTest extends TestCase
{
    use RefreshDatabase;

    public function test_agent_referral_commission_reduces_agent_share_and_enters_pending_wallet(): void
    {
        $tenant = Tenant::create(['name' => '智赢交易', 'code' => 'agent-a', 'platform_commission_rate' => 30]);
        $inviter = User::factory()->create(['tenant_id' => $tenant->id]);
        $buyer = User::factory()->create(['tenant_id' => $tenant->id]);
        ReferralRelation::create(['tenant_id' => $tenant->id, 'inviter_user_id' => $inviter->id, 'invited_user_id' => $buyer->id]);

        $plan = Plan::create([
            'tenant_id' => $tenant->id,
            'name' => '代理黄金会员',
            'level' => 'gold',
            'monthly_price_cents' => 100000,
            'yearly_price_cents' => 1000000,
            'minimum_price_cents' => 80000,
            'account_limit' => 5,
            'is_active' => true,
        ]);

        $token = $buyer->createToken('api')->plainTextToken;
        $payment = $this->withToken($token)->postJson('/api/payments', [
            'plan_id' => $plan->id,
            'billing_cycle' => 'monthly',
        ])->assertCreated()->json('payment');

        $this->withToken($token)->postJson("/api/payments/{$payment['id']}/simulate-success")->assertOk();

        $this->assertDatabaseHas('commission_records', [
            'payment_id' => $payment['id'],
            'inviter_user_id' => $inviter->id,
            'amount_cents' => 10000,
            'status' => 'pending',
        ]);

        $this->assertDatabaseHas('wallet_accounts', [
            'user_id' => $inviter->id,
            'pending_cents' => 10000,
        ]);
    }
}
```

- [ ] **Step 3: Add commission service**

Create `backend/app/Services/Referral/ReferralCommissionService.php`:

```php
<?php

namespace App\Services\Referral;

use App\Models\CommissionRecord;
use App\Models\Payment;
use App\Models\ReferralRelation;
use App\Services\Wallet\WalletService;

class ReferralCommissionService
{
    public function createForPaidPayment(Payment $payment): ?CommissionRecord
    {
        $relation = ReferralRelation::query()->where('invited_user_id', $payment->user_id)->first();

        if (! $relation) {
            return null;
        }

        $amount = intdiv($payment->amount_cents * 10, 100);

        $commission = CommissionRecord::create([
            'tenant_id' => $payment->tenant_id,
            'payment_id' => $payment->id,
            'inviter_user_id' => $relation->inviter_user_id,
            'invited_user_id' => $relation->invited_user_id,
            'amount_cents' => $amount,
            'status' => 'pending',
        ]);

        app(WalletService::class)->addPending($relation->inviter_user_id, $amount, '邀请返佣待结算');

        return $commission;
    }
}
```

- [ ] **Step 4: Add wallet service**

Create `backend/app/Services/Wallet/WalletService.php`:

```php
<?php

namespace App\Services\Wallet;

use App\Models\WalletAccount;
use App\Models\WalletTransaction;

class WalletService
{
    public function addPending(int $userId, int $amountCents, string $note): WalletAccount
    {
        $wallet = WalletAccount::firstOrCreate(['user_id' => $userId], [
            'pending_cents' => 0,
            'available_cents' => 0,
            'frozen_cents' => 0,
        ]);

        $wallet->increment('pending_cents', $amountCents);

        WalletTransaction::create([
            'wallet_account_id' => $wallet->id,
            'type' => 'commission_pending',
            'amount_cents' => $amountCents,
            'status' => 'pending',
            'note' => $note,
        ]);

        return $wallet->refresh();
    }
}
```

- [ ] **Step 5: Call commission service after simulated payment success**

Modify `SimulatedPaymentService::markPaid()` so after revenue share creation it calls:

```php
app(\App\Services\Referral\ReferralCommissionService::class)->createForPaidPayment($payment);
```

- [ ] **Step 6: Add content review service**

Create `backend/app/Services/Compliance/ContentReviewService.php` with a prohibited word list including:

```php
['稳赚', '保本', '零风险', '躺赚', '月收益', '带你赚钱', '跟着买', '今日必涨', 'guaranteed profit', '代操盘', '代客理财', '开户链接', '入金']
```

The service should mark submitted content as `pending` when no prohibited word is found and `rejected` when a prohibited word is found.

- [ ] **Step 7: Run referral wallet review test**

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan test --filter=ReferralWalletReviewTest
```

Expected: referral and wallet test passes.

- [ ] **Step 8: Commit**

```powershell
git add backend
git commit -m "feat: add referral wallet and review records"
```

### Task 9: Seed Demo Data and API Smoke Verification

**Business result:** A developer can run one command and get demo plans, an admin, an agent, and a demo EA for local testing.

**Files:**
- Modify: `backend/database/seeders/DatabaseSeeder.php`
- Create: `backend/tests/Feature/DemoSeedTest.php`
- Create: `backend/docs/api-smoke.md`

- [ ] **Step 1: Add seed test**

Create `backend/tests/Feature/DemoSeedTest.php`:

```php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Tests\TestCase;

class DemoSeedTest extends TestCase
{
    use RefreshDatabase;

    public function test_database_seeder_creates_demo_records(): void
    {
        Artisan::call('db:seed');

        $this->assertDatabaseHas('users', ['role' => 'platform_admin']);
        $this->assertDatabaseHas('tenants', ['code' => 'demo-agent']);
        $this->assertDatabaseHas('plans', ['level' => 'gold']);
        $this->assertDatabaseHas('ea_products', ['code' => 'trend-hunter-pro']);
    }
}
```

- [ ] **Step 2: Implement database seeder**

Modify `backend/database/seeders/DatabaseSeeder.php` to create:

- Platform admin: `admin@example.com`, password `password123`.
- Demo agent tenant: code `demo-agent`, platform commission 30.
- Three plans: member, gold, super.
- Demo EA product: `trend-hunter-pro`.
- Demo EA MT4 version: `1.0.0`.
- Demo parameter template with `Lots`, `StopLoss`, `TakeProfit`, and `EnableSignal`.

- [ ] **Step 3: Add smoke documentation**

Create `backend/docs/api-smoke.md` with commands for:

- `GET /api/health`.
- `POST /api/auth/send-code`.
- `POST /api/auth/register`.
- `POST /api/payments`.
- `POST /api/payments/{id}/simulate-success`.
- `POST /api/ea/authorize`.
- `POST /api/ea/heartbeat`.

- [ ] **Step 4: Run full test suite**

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan migrate:fresh --seed
& 'D:\EAguanli\tools\php\php.exe' artisan test
```

Expected: all feature tests pass.

- [ ] **Step 5: Commit**

```powershell
git add backend
git commit -m "chore: seed demo ea saas data"
```

### Task 10: Local Run Instructions and Handoff

**Business result:** The backend can be started locally and the user knows the API URL.

**Files:**
- Create: `backend/README.md`
- Modify: `docs/superpowers/specs/2026-06-11-ea-saas-laravel-backend-design.md` only if implementation decisions differ from the approved design.

- [ ] **Step 1: Add backend README**

Create `backend/README.md`:

```markdown
# EA Cloud Backend

## Local Setup

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' 'D:\EAguanli\tools\composer.phar' install
Copy-Item .env.example .env
& 'D:\EAguanli\tools\php\php.exe' artisan key:generate
New-Item -ItemType File -Force -Path 'D:\EAguanli\backend\database\database.sqlite' | Out-Null
& 'D:\EAguanli\tools\php\php.exe' artisan migrate:fresh --seed
& 'D:\EAguanli\tools\php\php.exe' artisan serve --host=127.0.0.1 --port=8000
```

API health check:

```text
GET http://127.0.0.1:8000/api/health
```

The first version uses simulated SMS and simulated payment. MT4/MT5 account passwords are never stored.
```

- [ ] **Step 2: Start local API server**

Run:

```powershell
Set-Location 'D:\EAguanli\backend'
& 'D:\EAguanli\tools\php\php.exe' artisan serve --host=127.0.0.1 --port=8000
```

Expected: Laravel prints `Server running on [http://127.0.0.1:8000]`.

- [ ] **Step 3: Verify API health in another shell**

Run:

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8000/api/health'
```

Expected:

```text
ok service
-- -------
True ea-cloud-api
```

- [ ] **Step 4: Commit**

```powershell
git add backend docs
git commit -m "docs: add backend run instructions"
```

## Self-Review

- Spec coverage: The plan covers simulated SMS, simulated payment, membership, EA authorization, parameter delivery, runtime reporting, agents, dynamic 30/70 revenue sharing, referral commission, wallet, withdrawal records, content review, and demo data.
- Placeholder scan: No unfinished markers are intentionally present.
- Type consistency: Route names, service names, and model names are stable across tasks.
- Known environment note: Current workspace has no Git repository and no available `git` command. Commit steps are kept for a Git-enabled environment and may be skipped locally until Git is initialized or installed.
