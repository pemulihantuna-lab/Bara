# Bara
<?php
// Load from environment variable instead
$botToken = getenv('8107961909:AAE_rCJHhok1kvexhXsRDBST9MqI_4aI6Sg');
$chatID   = getenv('8449961028');

if (!$botToken || !$chatID) {
    die("Missing Telegram credentials");
}

// Sanitize input
$nama  = htmlspecialchars($_POST['nama'] ?? '');
$hp    = htmlspecialchars($_POST['hp'] ?? '');
$pesan = htmlspecialchars($_POST['pesan'] ?? '');

// Validate input
if (empty($nama) || empty($hp) || empty($pesan)) {
    echo "Semua field harus diisi!";
    exit;
}

$message = "📩 *Pesan Baru dari Website*\n\n";
$message .= "👤 Nama: $nama\n";
$message .= "📱 HP: $hp\n";
$message .= "💬 Pesan: $pesan";

$url = "https://api.telegram.org/bot$botToken/sendMessage";

$data = [
    'chat_id' => $chatID,
    'text' => $message,
    'parse_mode' => 'Markdown'
];

$options = [
    'http' => [
        'header'  => "Content-type: application/x-www-form-urlencoded\r\n",
        'method'  => 'POST',
        'content' => http_build_query($data),
    ],
];

$context = stream_context_create($options);
$result = file_get_contents($url, false, $context);

if ($result) {
    echo "Pesan berhasil dikirim!";
} else {
    echo "Gagal mengirim pesan!";
}
?>
