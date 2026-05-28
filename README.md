<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Charming Crafts | Keychains & Earrings Shop</title>
    <style>
        /* Modern, Clean Aesthetic Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #faf7f5;
            color: #333;
        }

        /* Header & Navigation */
        header {
            background-color: #ffffff;
            padding: 1.5rem 2rem;
            text-align: center;
            border-bottom: 1px solid #eee;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        header h1 {
            font-size: 2rem;
            color: #4a3b32;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 0.9rem;
            color: #8a7a70;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* Product Grid Container */
        .container {
            max-width: 1200px;
            margin: 3rem auto;
            padding: 0 1.5rem;
        }

        .section-title {
            font-size: 1.5rem;
            color: #4a3b32;
            margin-bottom: 1.5rem;
            border-left: 4px solid #d4a373;
            padding-left: 0.5rem;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2.5rem;
            margin-bottom: 4rem;
        }

        /* Individual Product Card */
        .product-card {
            background: #ffffff;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        /* Placeholder for Product Images */
        .product-image {
            width: 100%;
            height: 320px;
            background-color: #eaddd7;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #8a7a70;
            font-weight: 500;
            position: relative;
        }

        /* Product Details */
        .product-info {
            padding: 1.5rem;
        }

        .product-tag {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #d4a373;
            font-weight: bold;
            margin-bottom: 0.5rem;
        }

        .product-name {
            font-size: 1.2rem;
            color: #2b221c;
            margin-bottom: 0.5rem;
        }

        .product-meta {
            font-size: 0.85rem;
            color: #666;
            margin-bottom: 1rem;
            line-height: 1.4;
        }

        .product-price-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 1rem;
        }

        .product-price {
            font-size: 1.3rem;
            font-weight: bold;
            color: #4a3b32;
        }

        /* Buy Button styling */
        .buy-btn {
            background-color: #d4a373;
            color: white;
            text-decoration: none;
            padding: 0.6rem 1.2rem;
            border-radius: 6px;
            font-size: 0.9rem;
            font-weight: 600;
            transition: background 0.2s ease;
        }

        .buy-btn:hover {
            background-color: #bfa280;
        }

        /* Footer */
        footer {
            background-color: #4a3b32;
            color: #f5efe6;
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Charming Crafts</h1>
        <p>Handmade Earrings & Custom Keychains</p>
    </header>

    <div class="container">
        
        <h2 class="section-title">Our Collection</h2>
        <div class="product-grid">

            <!-- Product 1 -->
            <div class="product-card">
                <div class="product-image">
                    <span>[Earring Image Here]</span>
                </div>
                <div class="product-info">
                    <div class="product-tag">Earrings</div>
                    <h3 class="product-name">Pastel Daisy Clay Studs</h3>
                    <p class="product-meta">Hypoallergenic stainless steel posts. Perfect lightweight floral accent.</p>
                    <div class="product-price-row">
                        <span class="product-price">$14.99</span>
                        <a href="https://wa.me/yourphone?text=Hi!%20I%20want%20to%20order%20the%20Pastel%20Daisy%20Clay%20Studs" target="_blank" class="buy-btn">Buy Now</a>
                    </div>
                </div>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <div class="product-image">
                    <span>[Keychain Image Here]</span>
                </div>
                <div class="product-info">
                    <div class="product-tag">Keychain</div>
                    <h3 class="product-name">Gold Flake Resin Initial</h3>
                    <p class="product-meta">Custom crystal clear resin poured with real 24k style gold leaf foil flakes.</p>
                    <div class="product-price-row">
                        <span class="product-price">$11.99</span>
                        <a href="https://wa.me/yourphone?text=Hi!%20I%20want%20to%20order%20the%20Gold%20Flake%20Resin%20Initial%20Keychain" target="_blank" class="buy-btn">Buy Now</a>
                    </div>
                </div>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <div class="product-image">
                    <span>[Earring Image Here]</span>
                </div>
                <div class="product-info">
                    <div class="product-tag">Earrings</div>
                    <h3 class="product-name">Celestial Moon Drop Earrings</h3>
                    <p class="product-meta">Gold-plated brass starry night pendants. Nickel-free and comfortable.</p>
                    <div class="product-price-row">
                        <span class="product-price">$16.50</span>
                        <a href="https://wa.me/yourphone?text=Hi!%20I%20want%20to%20order%20the%20Celestial%20Moon%20Drop%20Earrings" target="_blank" class="buy-btn">Buy Now</a>
                    </div>
                </div>
            </div>

            <!-- New Product 4 -->
            <div class="product-card">
                <div class="product-image">
                    <span>[Keychain Image Here]</span>
                </div>
                <div class="product-info">
                    <div class="product-tag">Keychain</div>
                    <h3 class="product-name">Pressed Fern Macrame Wristlet</h3>
                    <p class="product-meta">Hand-woven boho cotton wristlet paired with a mini real pressed fern charm.</p>
                    <div class="product-price-row">
                        <span class="product-price">$13.25</span>
                        <a href="https://wa.me/yourphone?text=Hi!%20I%20want%20to%20order%20the%20Pressed%20Fern%20Macrame%20Wristlet" target="_blank" class="buy-btn">Buy Now</a>
                    </div>
                </div>
            </div>

            <!-- New Product 5 -->
            <div class="product-card">
                <div class="product-image">
                    <span>[Earring Image Here]</span>
                </div>
                <div class="product-info">
                    <div class="product-tag">Earrings</div>
                    <h3 class="product-name">Terracotta Arch Geometric Drops</h3>
                    <p class="product-meta">Earth-toned polymer clay statement earrings with a trendy matte finish.</p>
                    <div class="product-price-row">
                        <span class="product-price">$18.00</span>
                        <a href="https://wa.me/yourphone?text=Hi!%20I%20want%20to%20order%20the%20Terracotta%20Arch%20Geometric%20Drops" target="_blank" class="buy-btn">Buy Now</a>
                    </div>
                </div>
            </div>

            <!-- New Product 6 -->
            <div class="product-card">
                <div class="product-image">
                    <span>[Keychain Image Here]</span>
                </div>
                <div class="product-info">
                    <div class="product-tag">Keychain</div>
                    <h3 class="product-name">Coffee Lover Acrylic Motel Tag</h3>
                    <p class="product-meta">Retro-style motel keychain. Perfect daily companion for caffeine enthusiasts.</p>
                    <div class="product-price-row">
                        <span class="product-price">$9.50</span>
                        <a href="https://wa.me/yourphone?text=Hi!%20I%20want%20to%20order%20the%20Coffee%20Lover%20Acrylic%20Motel%20Tag" target="_blank" class="buy-btn">Buy Now</a>
                    </div>
                </div>
            </div>

        </div>
    </div>

    <footer>
        <p>&copy; 2026 Charming Crafts. Built with love.</p>
    </footer>

</body>
</html>
