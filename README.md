<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StickerHub - Premium Stickers</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        /* ... (Baki purana CSS waisa hi rahega) ... */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Arial', sans-serif; }
        header { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 1rem 0; position: fixed; width: 100%; top: 0; z-index: 1000; }
        nav { max-width: 1200px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; padding: 0 2rem; }
        .logo { font-size: 1.8rem; font-weight: bold; }
        .nav-links { display: flex; list-style: none; gap: 2rem; }
        .nav-links a { color: white; text-decoration: none; }
        .cart-icon { position: relative; font-size: 1.5rem; cursor: pointer; }
        .cart-count { position: absolute; top: -8px; right: -8px; background: #ff6b6b; color: white; border-radius: 50%; width: 20px; height: 20px; font-size: 0.8rem; display: flex; align-items: center; justify-content: center; }
        
        .hero { background: #667eea; height: 60vh; display: flex; align-items: center; justify-content: center; text-align: center; color: white; margin-top: 70px; }
        
        .products { padding: 50px 2rem; max-width: 1200px; margin: 0 auto; }
        .section-title { text-align: center; font-size: 2.5rem; margin-bottom: 2rem; }
        .products-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem; }
        
        .product-card { background: white; border-radius: 15px; overflow: hidden; box-shadow: 0 5px 15px rgba(0,0,0,0.1); transition: 0.3s; }
        .product-card:hover { transform: translateY(-5px); }
        
        /* IMAGE STYLING */
        .product-image { height: 200px; width: 100%; overflow: hidden; background: #eee; }
        .product-image img { width: 100%; height: 100%; object-fit: cover; }
        
        .product-info { padding: 1.5rem; }
        .product-price { font-size: 1.3rem; font-weight: bold; color: #ff6b6b; margin: 10px 0; }
        .add-to-cart { width: 100%; background: #764ba2; color: white; border: none; padding: 10px; border-radius: 5px; cursor: pointer; }
    </style>
</head>
<body>

    <header>
        <nav>
            <div class="logo">🦄 StickerHub</div>
            <div class="cart-icon"><i class="fas fa-shopping-cart"></i><span class="cart-count" id="cartCount">0</span></div>
        </nav>
    </header>

    <section class="hero">
        <div>
            <h1>Coolest Stickers in Town!</h1>
            <p>Your laptop and water bottles deserve better.</p>
        </div>
    </section>

    <section class="products">
        <h2 class="section-title">New Arrivals</h2>
        <div class="products-grid">
            
            <div class="product-card" data-name="Anime Girl" data-price="4.99">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1618335829737-2228adfb8b82?q=80&w=500" alt="Sticker">
                </div>
                <div class="product-info">
                    <h3>Anime Spirit</h3>
                    <div class="product-price">$4.99</div>
                    <button class="add-to-cart" onclick="addToCart(this)">Add to Cart</button>
                </div>
            </div>

            <div class="product-card" data-name="Cyberpunk Logo" data-price="5.99">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1620641788421-7a1c342ea42e?q=80&w=500" alt="Sticker">
                </div>
                <div class="product-info">
                    <h3>Neon Vibes</h3>
                    <div class="product-price">$5.99</div>
                    <button class="add-to-cart" onclick="addToCart(this)">Add to Cart</button>
                </div>
            </div>

            <div class="product-card" data-name="Cute Cat" data-price="3.99">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?q=80&w=500" alt="Sticker">
                </div>
                <div class="product-info">
                    <h3>Meow Sticker</h3>
                    <div class="product-price">$3.99</div>
                    <button class="add-to-cart" onclick="addToCart(this)">Add to Cart</button>
                </div>
            </div>

        </div>
    </section>

    <script>
        let count = 0;
        function addToCart(btn) {
            count++;
            document.getElementById('cartCount').innerText = count;
            alert(btn.closest('.product-card').dataset.name + " added to cart!");
        }
    </script>
</body>
</html>
