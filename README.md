<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sunflowers | Toko Bunga Elegan</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #C59B27;
            --primary-light: #FDF8E7;
            --accent: #E2B741;
            --text: #443C25;
            --bg: #FAFAFA;
            --white: #FFFFFF;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            -webkit-tap-highlight-color: transparent;
        }

        h1, h2, h3, .brand-font {
            font-family: 'Playfair Display', serif;
        }

        header {
            background-color: var(--white);
            padding: 2rem 1rem;
            text-align: center;
            border-bottom: 1px solid var(--primary-light);
            box-shadow: 0 2px 15px rgba(0,0,0,0.02);
        }

        header h1 {
            font-size: 2.2rem;
            color: var(--primary);
            letter-spacing: 2px;
            margin-bottom: 0.5rem;
        }

        header p {
            font-style: italic;
            color: #777;
            font-size: 0.9rem;
            padding: 0 1rem;
        }

        .shop-banner-info {
            background-color: var(--primary-light);
            padding: 0.7rem 1rem;
            font-size: 0.85rem;
            text-align: center;
            border-bottom: 1px solid rgba(197, 155, 39, 0.2);
            display: none;
            word-break: break-word;
        }

        .container {
            max-width: 1200px;
            margin: 1.5rem auto;
            padding: 0 1rem;
        }

        /* Navigasi Switch yang Responsif di HP */
        .view-toggle {
            display: flex;
            justify-content: center;
            gap: 0.5rem;
            margin-bottom: 2rem;
        }

        .view-toggle .btn {
            flex: 1;
            max-width: 200px;
            text-align: center;
            padding: 0.7rem 1rem;
            font-size: 0.85rem;
        }

        .btn {
            background-color: var(--primary);
            color: var(--white);
            border: none;
            padding: 0.8rem 1.5rem;
            cursor: pointer;
            border-radius: 8px;
            transition: all 0.3s ease;
            font-size: 0.9rem;
            font-weight: 500;
            display: inline-block;
            text-align: center;
        }

        .btn:hover {
            background-color: #A47F1E;
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--primary);
            border: 1px solid var(--primary);
        }

        .btn-secondary:hover {
            background-color: var(--primary-light);
        }

        /* Katalog Fleksibel (Sama rapinya di HP & Laptop) */
        .catalog {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 1.5rem;
        }

        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 3rem 1.5rem;
            color: #888;
            background: var(--white);
            border-radius: 12px;
            border: 2px dashed #DDD;
            font-size: 0.9rem;
        }

        .product-card {
            background: var(--white);
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.03);
            position: relative;
            display: flex;
            flex-direction: column;
            border: 1px solid rgba(197, 155, 39, 0.1);
        }

        .product-img {
            width: 100%;
            height: 280px;
            object-fit: cover;
            background-color: #f3f3f3;
        }

        .product-info {
            padding: 1.25rem;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-title {
            font-size: 1.15rem;
            margin-bottom: 0.4rem;
            color: var(--primary);
        }

        .product-price {
            font-weight: 600;
            color: var(--text);
            margin-bottom: 1rem;
            font-size: 1rem;
        }

        .status-badge {
            position: absolute;
            top: 12px;
            right: 12px;
            padding: 0.3rem 0.8rem;
            border-radius: 30px;
            font-size: 0.7rem;
            font-weight: 600;
            z-index: 2;
        }

        .status-ready { background-color: #E2F0D9; color: #385723; }
        .status-sold { background-color: #FCE4D6; color: #C65911; }

        /* Login & Dashboard Box */
        .admin-panel {
            display: none;
            background: var(--white);
            padding: 1.5rem;
            border-radius: 12px;
            box-shadow: 0 4px 25px rgba(0,0,0,0.03);
            margin-bottom: 2rem;
            border: 1px solid rgba(0,0,0,0.05);
        }

        .login-box {
            max-width: 450px;
            margin: 1rem auto;
            padding: 1.75rem;
            background: var(--white);
            border-radius: 12px;
            box-shadow: 0 4px 25px rgba(0,0,0,0.05);
            border: 1px solid #EFEFEF;
        }

        .seller-badge-info {
            background: var(--primary-light);
            padding: 1rem;
            border-radius: 8px;
            margin-bottom: 1.5rem;
            border-left: 4px solid var(--primary);
            font-size: 0.9rem;
        }

        /* Form Kombinasi Tinggi di HP */
        .form-group {
            margin-bottom: 1.2rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.4rem;
            font-size: 0.85rem;
            font-weight: 600;
        }

        .form-group input, .form-group textarea, .form-group select {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid #E2E2E2;
            border-radius: 8px;
            font-size: 0.95rem; /* Menghindari auto-zoom otomatis di browser iOS/Safari HP */
            font-family: inherit;
        }

        .form-group input:focus, .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
        }

        /* Tabel Pesanan Menjadi Card Scrollable di Layar HP */
        .table-responsive {
            width: 100%;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
            margin-top: 1rem;
        }

        .order-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.85rem;
            min-width: 500px; /* Mencegah tabel gepeng berhimpitan di HP */
        }

        .order-table th, .order-table td {
            border: 1px solid #EFEFEF;
            padding: 0.75rem;
            text-align: left;
        }

        .order-table th {
            background-color: var(--primary-light);
            white-space: nowrap;
        }

        /* Tata Letak Dua Kolom Komputer & Otomatis Satu Kolom di HP */
        .flex-container {
            display: grid; 
            grid-template-columns: 1fr; 
            gap: 2rem;
        }

        @media(min-width: 769px){
            .flex-container { 
                grid-template-columns: 1fr 1.2fr; 
                gap: 2.5rem;
            }
            .admin-panel { padding: 2.5rem; }
            .login-box { padding: 2.5rem; margin: 2rem auto; }
            header h1 { font-size: 2.8rem; }
            header p { font-size: 0.95rem; }
        }

        /* Modal Fullscreen Halus di HP */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(68, 60, 37, 0.4);
            backdrop-filter: blur(4px);
            justify-content: center;
            align-items: center;
            z-index: 1000;
            padding: 1rem;
        }

        .modal-content {
            background: var(--white);
            padding: 1.5rem;
            border-radius: 12px;
            max-width: 550px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
        }

        @media(min-width: 769px) {
            .modal-content { padding: 2.5rem; }
        }
    </style>
</head>
<body>

    <header>
        <h1 id="main-logo-title">SUNFLOWERS</h1>
        <p>Selamat Datang Di Website Kami!</p>
    </header>

    <div id="shop-banner" class="shop-banner-info"></div>

    <div class="container">
        <div class="view-toggle">
            <button class="btn" id="view-customer-btn" onclick="switchView('customer')">Menu Pelanggan</button>
            <button class="btn btn-secondary" id="view-admin-btn" onclick="switchView('admin')">Menu Penjual</button>
        </div>

        <div id="admin-login" class="login-box" style="display: none;">
            <h2 style="margin-bottom: 1.2rem; text-align: center; color: var(--primary); font-size: 1.5rem;">Login Pemilik Toko</h2>
            <form id="login-form" onsubmit="handleManualLogin(event)">
                <div class="form-group">
                    <label>Username <span style="color:#888; font-weight:normal;">(Opsional)</span></label>
                    <input type="text" id="login-username" placeholder="Masukkan username Anda">
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="login-password" required placeholder="Masukkan password Anda">
                </div>
                <hr style="border:0; border-top:1px solid #EEE; margin: 1.2rem 0;">
                
                <div class="form-group">
                    <label>Nama Toko Anda <span style="color:red;">*</span></label>
                    <input type="text" id="login-shop-name" required placeholder="Contoh: Sunflowers Surabaya">
                </div>
                <div class="form-group">
                    <label>Alamat Lengkap Toko <span style="color:red;">*</span></label>
                    <textarea id="login-shop-address" rows="2" required placeholder="Contoh: Jl. Anggrek No. 12, Kota Surabaya"></textarea>
                </div>
                
                <button type="submit" class="btn" style="width: 100%; margin-top: 0.5rem;">Masuk & Aktifkan Toko</button>
            </form>
        </div>

        <div id="admin-view" class="admin-panel">
            <div class="seller-badge-info" id="seller-identity-display"></div>
            
            <h2 style="margin-bottom: 1.5rem; font-size: 1.6rem; color: var(--primary); border-bottom: 2px solid var(--primary-light); padding-bottom: 0.4rem;">Panel Manajemen Toko</h2>
            
            <div class="flex-container">
                <div>
                    <h3 style="margin-bottom: 1rem; font-size: 1.2rem;">Tambah Item Baru</h3>
                    <form id="product-form">
                        <div class="form-group">
                            <label>Nama Item / Produk</label>
                            <input type="text" id="prod-title" required placeholder="Contoh: Buket Bunga Matahari Asri">
                        </div>
                        <div style="display: flex; gap: 0.75rem;">
                            <div class="form-group" style="flex: 1;">
                                <label>Harga (Rp)</label>
                                <input type="number" id="prod-price" required placeholder="150000">
                            </div>
                            <div class="form-group" style="flex: 1;">
                                <label>Status</label>
                                <select id="prod-status">
                                    <option value="Tersedia">Tersedia</option>
                                    <option value="Habis Terjual">Habis</option>
                                </select>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Foto Produk (Dari Galeri Perangkat)</label>
                            <input type="file" id="prod-img" accept="image/*" required style="padding: 0.5rem 0.8rem;">
                        </div>
                        <button type="button" class="btn" onclick="addProduct()" style="width: 100%;">Simpan ke Katalog</button>
                    </form>

                    <div style="margin-top: 2rem; background: #FFF; border: 1px dashed var(--primary); padding: 1.25rem; border-radius: 8px;">
                        <h3 style="font-size:1.1rem; margin-bottom: 0.5rem;">Informasi Rekening</h3>
                        <div class="form-group" style="margin-bottom:0;">
                            <input type="text" id="bank-details-input" value="Bank BCA: 987-654-3210 a/n Sunflowers Florist" onchange="updateBankDetails()">
                        </div>
                    </div>
                </div>

                <div>
                    <h3 style="margin-bottom: 1rem; font-size: 1.2rem;">Daftar Pesanan Pelanggan</h3>
                    <div class="table-responsive">
                        <table class="order-table">
                            <thead>
                                <tr>
                                    <th>Data Pelanggan</th>
                                    <th>Detail Order</th>
                                    <th>Metode & Status</th>
                                    <th>Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="admin-orders-list">
                                </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <div id="customer-view">
            <div class="catalog" id="customer-catalog">
                </div>
        </div>
    </div>

    <div class="modal" id="order-modal">
        <div class="modal-content">
            <h2 style="margin-bottom: 1.25rem; color: var(--primary); font-size: 1.4rem;" id="modal-product-title">Isi Detail Pesanan</h2>
            <form id="customer-order-form">
                <input type="hidden" id="order-item-id">
                
                <div class="form-group">
                    <label>Nama Lengkap Anda</label>
                    <input type="text" id="cust-name" required placeholder="Contoh: Budi Santoso">
                </div>
                
                <div class="form-group">
                    <label>Alamat Lengkap Pengiriman</label>
                    <textarea id="cust-address" rows="3" required placeholder="Tuliskan nama jalan, nomor rumah, RT/RW, dan kota"></textarea>
                </div>

                <div class="form-group">
                    <label>Rincian Tambahan Kustomisasi Karangan</label>
                    <textarea id="cust-details" rows="3" placeholder="Contoh: Bungkus pakai kertas tisu cokelat tua, selipkan kartu ucapan kosong."></textarea>
                </div>

                <div class="form-group">
                    <label>Metode Pembayaran</label>
                    <select id="cust-payment" onchange="togglePaymentInstructions()">
                        <option value="COD">Bayar di Tempat (COD)</option>
                        <option value="Transfer">Transfer Bank</option>
                    </select>
                </div>

                <div id="transfer-instructions" class="form-group" style="display: none; background: var(--primary-light); padding: 1rem; border-radius: 8px;">
                    <p style="font-weight: 600; font-size: 0.8rem; color: #555;">Silakan transfer ke:</p>
                    <p id="display-bank-details" style="font-size: 1rem; color: var(--primary); font-weight: bold; margin-top: 0.2rem; word-break: break-all;"></p>
                </div>

                <div style="display: flex; gap: 0.5rem; margin-top: 1.5rem; justify-content: flex-end;">
                    <button type="button" class="btn btn-secondary" onclick="closeOrderModal()" style="flex:1; max-width: 120px;">Batal</button>
                    <button type="submit" class="btn" style="flex:1; max-width: 180px;">Kirim Pesanan</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        let products = [];
        let orders = [];
        let bankDetails = "Bank BCA: 987-654-3210 a/n Sunflowers Florist";
        
        let isLoggedIn = false;
        let storeName = "";
        let storeAddress = "";

        function handleManualLogin(event) {
            event.preventDefault();
            
            const usernameInput = document.getElementById('login-username').value;
            storeName = document.getElementById('login-shop-name').value;
            storeAddress = document.getElementById('login-shop-address').value;

            isLoggedIn = true;

            document.getElementById('main-logo-title').innerText = storeName.toUpperCase();
            
            const shopBanner = document.getElementById('shop-banner');
            shopBanner.innerHTML = `📍 <strong>Alamat Toko:</strong> ${storeAddress}`;
            shopBanner.style.display = 'block';

            const identityDisplay = document.getElementById('seller-identity-display');
            identityDisplay.innerHTML = `
                <p style="margin: 0; font-size: 0.8rem; color: #666;">Identitas Pemilik Aktif:</p>
                <h3 style="color: var(--primary); font-size: 1.3rem;">${storeName}</h3>
                <p style="font-size: 0.85rem; margin-top: 0.2rem; color:#555;">🏠 ${storeAddress} ${usernameInput ? `| User: <strong>${usernameInput}</strong>` : ''}</p>
            `;

            switchView('admin');
        }

        function renderCatalog() {
            const catalogContainer = document.getElementById('customer-catalog');
            catalogContainer.innerHTML = '';

            if (products.length === 0) {
                catalogContainer.innerHTML = `
                    <div class="empty-state">
                        <h3>Katalog Masih Kosong</h3>
                        <p style="margin-top:0.4rem; font-size: 0.85rem;">Silakan masuk ke <strong>Menu Penjual</strong> untuk mengisi produk langsung dari galeri HP.</p>
                    </div>`;
                return;
            }

            products.forEach(product => {
                const isReady = product.status === 'Tersedia';
                const card = document.createElement('div');
                card.className = 'product-card';
                card.innerHTML = `
                    <span class="status-badge ${isReady ? 'status-ready' : 'status-sold'}">${product.status}</span>
                    <img src="${product.img}" alt="${product.title}" class="product-img">
                    <div class="product-info">
                        <h3 class="product-title">${product.title}</h3>
                        <p class="product-price">Rp ${product.price.toLocaleString('id-ID')}</p>
                        <button class="btn ${!isReady ? 'btn-secondary' : ''}" 
                                style="margin-top: auto; width: 100%;" 
                                ${!isReady ? 'disabled' : ''} 
                                onclick="openOrderModal(${product.id})">
                            ${isReady ? 'Pesan Sekarang' : 'Stok Habis'}
                        </button>
                    </div>
                `;
                catalogContainer.appendChild(card);
            });
        }

        function renderOrders() {
            const ordersContainer = document.getElementById('admin-orders-list');
            ordersContainer.innerHTML = '';

            if (orders.length === 0) {
                ordersContainer.innerHTML = `<tr><td colspan="4" style="text-align:center; color:#999; padding:1.5rem;">Belum ada pesanan masuk.</td></tr>`;
                return;
            }

            orders.forEach(order => {
                const product = products.find(p => p.id === order.productId);
                ordersContainer.innerHTML += `
                    <tr style="${order.completed ? 'opacity: 0.6; background-color: #f9f9f9;' : ''}">
                        <td>
                            <strong>${order.customerName}</strong><br>
                            <span style="font-size:0.75rem; color:#666; display:block; max-width:200px; white-space:normal;">${order.customerAddress}</span>
                        </td>
                        <td>
                            <span style="color:var(--primary); font-weight:bold;">${product ? product.title : 'Item Dihapus'}</span><br>
                            <span style="font-size:0.8rem; color:#555; display:block; max-width:200px; white-space:normal;">Catatan: ${order.details || '-'}</span>
                        </td>
                        <td>
                            <strong>${order.paymentMethod}</strong><br>
                            <span style="font-size:0.75rem; font-weight:600; color:${order.paid ? '#2e7d32' : '#ef6c00'}">
                                ${order.paid ? '✓ Selesai' : '⚡ Menunggu'}
                            </span>
                        </td>
                        <td>
                            ${!order.completed ? 
                                `<button class="btn" style="padding: 0.4rem 0.6rem; font-size: 0.75rem; white-space:nowrap;" onclick="completeOrder(${order.id})">Selesai</button>` 
                                : `<span style="color:#2e7d32; font-weight:bold;">✓ Selesai</span>`
                            }
                        </td>
                    </tr>
                `;
            });
        }

        function addProduct() {
            const title = document.getElementById('prod-title').value;
            const price = parseFloat(document.getElementById('prod-price').value);
            const status = document.getElementById('prod-status').value;
            const imgInput = document.getElementById('prod-img');

            if (!title || !price || !imgInput.files[0]) {
                alert('Mohon lengkapi data bungkusan bunga dan ambil berkas dari galeri.');
                return;
            }

            const reader = new FileReader();
            reader.onload = function (e) {
                const newProduct = {
                    id: Date.now(),
                    title: title,
                    price: price,
                    status: status,
                    img: e.target.result
                };

                products.unshift(newProduct);
                renderCatalog();
                document.getElementById('product-form').reset();
                alert('Item bunga sukses dimasukkan ke etalase!');
            };
            reader.readAsDataURL(imgInput.files[0]);
        }

        function switchView(view) {
            if (view === 'admin') {
                document.getElementById('customer-view').style.display = 'none';
                document.getElementById('view-admin-btn').classList.remove('btn-secondary');
                document.getElementById('view-customer-btn').classList.add('btn-secondary');
                
                if (!isLoggedIn) {
                    document.getElementById('admin-login').style.display = 'block';
                    document.getElementById('admin-view').style.display = 'none';
                } else {
                    document.getElementById('admin-login').style.display = 'none';
                    document.getElementById('admin-view').style.display = 'block';
                    renderOrders();
                }
            } else {
                document.getElementById('admin-login').style.display = 'none';
                document.getElementById('admin-view').style.display = 'none';
                document.getElementById('customer-view').style.display = 'block';
                document.getElementById('view-customer-btn').classList.remove('btn-secondary');
                document.getElementById('view-admin-btn').classList.add('add-secondary').classList?.add('btn-secondary') || document.getElementById('view-admin-btn').classList.add('btn-secondary');
                renderCatalog();
            }
        }

        function openOrderModal(productId) {
            const product = products.find(p => p.id === productId);
            document.getElementById('order-item-id').value = productId;
            document.getElementById('modal-product-title').innerText = `Pesan: ${product.title}`;
            document.getElementById('display-bank-details').innerText = bankDetails;
            document.getElementById('order-modal').style.display = 'flex';
        }

        function closeOrderModal() {
            document.getElementById('order-modal').style.display = 'none';
            document.getElementById('customer-order-form').reset();
            document.getElementById('transfer-instructions').style.display = 'none';
        }

        function togglePaymentInstructions() {
            const paymentMethod = document.getElementById('cust-payment').value;
            const instructions = document.getElementById('transfer-instructions');
            instructions.style.display = (paymentMethod === 'Transfer') ? 'block' : 'none';
        }

        function updateBankDetails() {
            bankDetails = document.getElementById('bank-details-input').value;
        }

        document.getElementById('customer-order-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const productId = parseInt(document.getElementById('order-item-id').value);
            const name = document.getElementById('cust-name').value;
            const address = document.getElementById('cust-address').value;
            const details = document.getElementById('cust-details').value;
            const payment = document.getElementById('cust-payment').value;

            const newOrder = {
                id: Date.now(),
                productId: productId,
                customerName: name,
                customerAddress: address,
                details: details,
                paymentMethod: payment,
                paid: false,
                completed: false
            };

            orders.push(newOrder);
            alert(`Terima kasih ${name}, rincian pesanan Anda berhasil dikirim ke toko!`);
            closeOrderModal();
            renderOrders();
        });

        function completeOrder(orderId) {
            const order = orders.find(o => o.id === orderId);
            if (order) {
                order.paid = true;
                order.completed = true;
                
                const product = products.find(p => p.id === order.productId);
                if (product) product.status = "Habis Terjual";
                
                renderCatalog();
                renderOrders();
            }
        }

        renderCatalog();
    </script>
</body>
</html>
