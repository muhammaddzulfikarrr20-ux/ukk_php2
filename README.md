






.<?php
include "koneksi.php";

$keyword = isset($_GET['cari']) ? trim($_GET['cari']) : "";

if ($keyword !== "") {
    $like = "%" . $keyword . "%";
    $stmt = mysqli_prepare($conn, "SELECT id, nis, nama, kelas, alamat FROM siswa WHERE nis LIKE ? OR nama LIKE ? OR kelas LIKE ? ORDER BY id DESC");
    mysqli_stmt_bind_param($stmt, "sss", $like, $like, $like);
    mysqli_stmt_execute($stmt);
    $result = mysqli_stmt_get_result($stmt);
} else {
    $result = mysqli_query($conn, "SELECT id, nis, nama, kelas, alamat FROM siswa ORDER BY id DESC");
}
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Data Siswa</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Data Siswa</h1>
            <a href="tambah.php" class="btn btn-primary">+ Tambah Siswa</a>
        </div>

        <form method="GET" action="index.php" class="search-form">
            <input type="text" name="cari" placeholder="Cari NIS, nama, atau kelas..." value="<?= htmlspecialchars($keyword) ?>">
            <button type="submit" class="btn btn-secondary">Cari</button>
            <?php if ($keyword !== ""): ?>
                <a href="index.php" class="btn btn-reset">Reset</a>
            <?php endif; ?>
        </form>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>No</th>
                        <th>NIS</th>
                        <th>Nama</th>
                        <th>Kelas</th>
                        <th>Alamat</th>
                        <th>Aksi</th>
                    </tr>
                </thead>
                <tbody>
                    <?php if ($result && mysqli_num_rows($result) > 0): ?>
                        <?php $no = 1; ?>
                        <?php while ($row = mysqli_fetch_assoc($result)): ?>
                            <tr>
                                <td><?= $no++ ?></td>
                                <td><?= htmlspecialchars($row['nis']) ?></td>
                                <td><?= htmlspecialchars($row['nama']) ?></td>
                                <td><?= htmlspecialchars($row['kelas']) ?></td>
                                <td><?= htmlspecialchars($row['alamat']) ?></td>
                                <td class="aksi">
                                    <a href="edit.php?id=<?= (int)$row['id'] ?>" class="btn btn-edit">Edit</a>
                                    <a href="hapus.php?id=<?= (int)$row['id'] ?>" class="btn btn-hapus" onclick="return confirm('Yakin ingin menghapus data ini?')">Hapus</a>
                                </td>
                            </tr>
                        <?php endwhile; ?>
                    <?php else: ?>
                        <tr>
                            <td colspan="6" class="empty">Data siswa belum ada atau tidak ditemukan.</td>
                        </tr>
                    <?php endif; ?>
                </tbody>
            </table>
        </div>
    </div>
</body>
</html>
