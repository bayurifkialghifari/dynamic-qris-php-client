# Dynamic QRIS PHP Client for Laravel

[![Latest Version on Packagist](https://img.shields.io/packagist/v/bayurifkialghifari/dynamic-qris-php-client.svg?style=flat-square)](https://packagist.org/packages/bayurifkialghifari/dynamic-qris-php-client)
[![Tests](https://img.shields.io/github/actions/workflow/status/bayurifkialghifari/dynamic-qris-php-client/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/bayurifkialghifari/dynamic-qris-php-client/actions/workflows/tests.yml)
[![Total Downloads](https://img.shields.io/packagist/dt/bayurifkialghifari/dynamic-qris-php-client.svg?style=flat-square)](https://packagist.org/packages/bayurifkialghifari/dynamic-qris-php-client)

Client Laravel modular untuk Dynamic QRIS Gateway dengan DTO request/response, facade, service provider, dan konfigurasi publish. Mendukung ShopeePay, GoPay, pemilihan akun provider, idempotency, mutasi, serta long-poll pembayaran.

Untuk mulai menggunakan SDK, daftar melalui [website KQRIS](https://kqris.web.id/) atau langsung buka [bot Telegram @karuhunqris_bot](https://t.me/karuhunqris_bot) untuk mendapatkan API key merchant. Panduan endpoint tersedia di [dokumentasi API](https://kqris.web.id/reference#description/introduction).

## Instalasi

PHP 8.3+ dan Laravel 12 atau 13.

```bash
composer require bayurifkialghifari/dynamic-qris-php-client
```

Publish konfigurasi Laravel:

```bash
php artisan vendor:publish --tag=dynamic-qris-config
```

Service provider dan facade terdaftar lewat Laravel package discovery.

## Konfigurasi

```env
DYNAMIC_QRIS_BASE_URL=https://kqris.web.id
DYNAMIC_QRIS_API_KEY=your-merchant-api-key
DYNAMIC_QRIS_TIMEOUT=30
DYNAMIC_QRIS_CONNECT_TIMEOUT=10
```

Config berada di config/dynamic-qris.php. Base URL default adalah https://kqris.web.id. Timeout PHP memakai detik. base_url mendukung prefix reverse proxy.

## Quick start dengan DTO

```php
use Bayurifkialghifari\DynamicQris\DTOs\CreateTransactionRequest;
use Bayurifkialghifari\DynamicQris\DTOs\CheckPaymentRequest;
use Bayurifkialghifari\DynamicQris\DTOs\RequestOptions;
use Bayurifkialghifari\DynamicQris\Facades\DynamicQris;

$account = DynamicQris::account()->get();
echo $account->balance;

$tx = DynamicQris::transaction()->create(
    new CreateTransactionRequest(amount: 10000, provider: 'shopee:store'),
    new RequestOptions(idempotencyKey: 'order-123'),
);
echo $tx->qrisUrl;
echo $tx->amount; // Nominal yang harus dibayar, termasuk kode unik.

$result = DynamicQris::payment()->check(new CheckPaymentRequest(token: $tx->token));
if ($result->paid) {
    echo $result->transaction->transactionId;
}
```

Array request juga didukung. Field array mengikuti kontrak API:

```php
$tx = DynamicQris::transaction()->create(
    ['amount' => 10000, 'provider' => 'gopay:store'],
    new RequestOptions(idempotencyKey: 'order-456'),
);
```

## Dependency injection

```php
use Bayurifkialghifari\DynamicQris\DynamicQrisClient;

final class CheckoutService
{
    public function __construct(private DynamicQrisClient $qris) {}

    public function balance(): int
    {
        return $this->qris->account()->get()->balance;
    }
}
```

Modul dapat diakses lewat method ($client->qris()) atau properti ($client->qris). Untuk beberapa gateway, buat new DynamicQrisClient(baseUrl: ..., apiKey: ...) di dalam aplikasi Laravel. Override per tenant memakai RequestOptions(apiKey: 'tenant-key') dan tidak mengubah singleton.

## Modul dan response

| Method | DTO / hasil |
| --- | --- |
| account()->get(options?) | Account dengan ProviderAccount[] |
| transaction()->create(request, options?) | CreatedTransaction (QRIS / Bank Transfer) |
| qris()->create(request, options?) | Qris (Legacy / Deprecated) |
| qris()->url(id) | URL gambar, tanpa HTTP request |
| qris()->raw(id, options?) | String payload QRIS |
| qris()->image(id, options?) | String bytes PNG |
| payment()->check(request, options?) | PaymentResult, PaymentData, Transaction |
| transactions()->list(query?, options?) | TransactionsResult dengan Transaction[] |
| transactions()->all(provider?, options?) | TransactionsResult dengan period/totalCount |
| token()->status(provider?, options?) | TokenStatus |
| token()->update(request, options?) | TokenUpdate |
| system()->health(options?) | Health, public |
| system()->ready(options?) | Readiness, public |
| system()->logs(options?) | Array log, perlu API key |
| webhook()->verifySignature(payload, sig, sec) | bool validasi HMAC-SHA256 signature |
| webhook()->constructEvent(payload, sig, sec, delId?) | WebhookEvent ber-type dengan WebhookPayload |
| webhook()->verifyDelivery(delId, seenDeliveries) | bool cek idempotency x-karuhun-delivery |

Properti DTO menggunakan camelCase (qrisUrl, requestedAmount, providerSelector, totalAmount). Semua response DTO menyimpan raw serta menyediakan toArray() / JSON serialization untuk mengembalikan kontrak API asli. Metadata paid/status dan total_amount tetap tersimpan pada response yang relevan.

Account juga menyertakan status langganan: subscriptionActive, subscriptionExpiresAt, subscriptionDaysRemaining, subscriptionPricePerDay, dan subscriptionPrice30d. Saat langganan aktif, qrisCreationFee bernilai 0.

## Webhooks

Gateway otomatis mengirim HTTP POST `payment.success` ke `callback_url` pesanan atau Webhook URL default di CMS saat pembayaran lunas. Verifikasi signature dan idempotency key di controller Laravel:

```php
namespace App\Http\Controllers;

use Bayurifkialghifari\DynamicQris\Facades\DynamicQris;
use Bayurifkialghifari\DynamicQris\Exceptions\DynamicQrisException;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;

final class QrisWebhookController extends Controller
{
    public function handle(Request $request)
    {
        $signature = $request->header('x-karuhun-signature', '');
        $deliveryId = $request->header('x-karuhun-delivery', '');
        $secret = config('services.dynamic_qris.webhook_secret');

        try {
            // 1. Verifikasi tanda tangan HMAC-SHA256 & parse event DTO
            $event = DynamicQris::webhook()->constructEvent(
                payload: $request->getContent(),
                signature: $signature,
                secret: $secret,
                deliveryId: $deliveryId,
            );

            // 2. Cegah double-order fulfillment via deliveryId (idempotency)
            $isFresh = DynamicQris::webhook()->verifyDelivery($deliveryId, function (string $id) {
                return ! Cache::add("qris_delivery:{$id}", true, now()->addHours(24));
            });
            if (! $isFresh) {
                return response()->json(['received' => true, 'duplicate' => true]);
            }

            // 3. Proses pesanan
            $payload = $event->payload;
            // $payload->token, $payload->totalAmount, $payload->paidAt
            Order::where('qris_token', $payload->token)->update(['status' => 'paid']);

            return response()->json(['success' => true]);
        } catch (DynamicQrisException $e) {
            return response()->json(['error' => $e->getMessage()], 401);
        }
    }
}
```

## Long polling

```php
$result = DynamicQris::payment()->check(new CheckPaymentRequest(
    token: 'saved-qris-token',
    wait: true,
    timeout: 120,
    pollingInterval: 3,
));
// $result->status: success, pending, atau expired.
```

wait memakai satu request server long-poll. timeout adalah detik (1–300) dan pollingInterval detik (2–300). Timeout HTTP otomatis menjadi sekurangnya timeout + pollingInterval + 15 detik. RequestOptions(timeout: 5) tetap menimpa default tersebut. Jalankan long polling di worker jika request web aplikasi memiliki batas waktu pendek.

## Mutasi, QR PNG, dan token

```php
use Bayurifkialghifari\DynamicQris\DTOs\TransactionsQuery;
use Bayurifkialghifari\DynamicQris\DTOs\UpdateTokenRequest;

$page = DynamicQris::transactions()->list(new TransactionsQuery(
    provider: 'gopay:store', startTime: time() - 86400, endTime: time(),
    pageSize: 50, nextPosition: '',
));
echo $page->totalAmount; // String dari gateway.
// Lanjutkan dengan $page->nextPosition, hingga cursor kosong.

$month = DynamicQris::transactions()->all('gopay:store');
echo $month->period; // Bulan berjalan WIB.
file_put_contents(storage_path('app/payment.png'), DynamicQris::qris()->image('saved-qris-token'));

$status = DynamicQris::token()->status('shopee:store');
echo $status->tokenStatus; // valid, invalid, atau not_set.
DynamicQris::token()->update(new UpdateTokenRequest(token: 'new-token', provider: 'shopee:store'));
```

Status kredensial invalid/not_set dengan HTTP 200 dikembalikan sebagai DTO, meskipun success: false. Update token hanya untuk ShopeePay; sesi GoPay dikelola lewat bot gateway. Header custom ShopeePay tersedia melalui RequestOptions(shopeeToken: '...') pada pengecekan pembayaran.

## Idempotency, nominal, dan error

Gunakan integer Rupiah positif. requestedAmount adalah nominal pesanan dan amount mencakup uniqueCode. creationFee dipotong dari saldo merchant; biaya aktual dapat dibaca lewat account()->get()->qrisCreationFee. Provider kosong memakai akun aktif, sedangkan token pembayaran terikat akun pembuat QRIS.

Simpan token dan idempotency key bersama pesanan. Request ulang dengan key serta input yang sama mengembalikan QRIS lama (idempotentReplay: true) tanpa membuat pembayaran baru. Client mengirim satu request per pemanggilan.

```php
use Bayurifkialghifari\DynamicQris\Exceptions\DynamicQrisException;

try {
    DynamicQris::transaction()->create(['amount' => 10000], new RequestOptions(idempotencyKey: 'order-789'));
} catch (DynamicQrisException $error) {
    if ($error->status === 402) {
        // Tawarkan isi saldo merchant melalui bot gateway.
    }
    report($error);
}
```

Exception menyimpan status HTTP dan response asli. Gangguan koneksi/timeout menggunakan status 0 dan getPrevious(). Input tidak valid menghasilkan InvalidArgumentException sebelum request. Redirect ditolak. RequestOptions juga menerima apiKey untuk override autentikasi per request.

## Testing dan formatting

```bash
composer install
composer test
composer format
composer format:check
composer validate --strict
```

PHPUnit + Orchestra Testbench memverifikasi HTTP contract, DTO, facade, singleton, config publish, dan validasi dengan Http::fake(). Semua request di luar fake ditolak. Contoh checkout ada di [examples/CheckoutService.php](examples/CheckoutService.php); [CHANGELOG](CHANGELOG.md), [MIT License](LICENSE).
