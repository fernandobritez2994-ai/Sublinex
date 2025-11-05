# <!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SUBLINEX - Catálogo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
            animation: fadeInDown 1s ease;
        }

        h1 {
            font-size: 3em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            letter-spacing: 3px;
        }

        .subtitle {
            font-size: 1.2em;
            opacity: 0.9;
        }

        .filters {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 12px 30px;
            border: none;
            background: rgba(255,255,255,0.2);
            color: white;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1em;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            border: 2px solid rgba(255,255,255,0.3);
        }

        .filter-btn:hover {
            background: rgba(255,255,255,0.3);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        .filter-btn.active {
            background: white;
            color: #667eea;
            font-weight: bold;
        }

        .catalog {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }

        .product-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            transition: all 0.3s ease;
            animation: fadeInUp 0.6s ease;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.4);
        }

        .product-image {
            width: 100%;
            height: 250px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            background: #f5f5f5;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .product-info {
            padding: 20px;
        }

        .product-name {
            font-size: 1.5em;
            color: #667eea;
            margin-bottom: 10px;
            font-weight: bold;
        }

        .product-description {
            color: #666;
            margin-bottom: 15px;
            line-height: 1.6;
        }

        .product-price {
            font-size: 1.8em;
            color: #764ba2;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .product-btn {
            width: 100%;
            padding: 12px;
            border: none;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1em;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .product-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hidden {
            display: none;
        }

        footer {
            text-align: center;
            color: white;
            padding: 20px;
            margin-top: 40px;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2em;
            }
            
            .catalog {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>✨ SUBLINEX ✨</h1>
            <p class="subtitle">Personaliza tus momentos con estilo</p>
        </header>

        <div class="filters">
            <button class="filter-btn active" onclick="filterProducts('todos')">Todos</button>
            <button class="filter-btn" onclick="filterProducts('tazas')">Tazas</button>
            <button class="filter-btn" onclick="filterProducts('remeras')">Remeras</button>
            <button class="filter-btn" onclick="filterProducts('llaveros')">Llaveros</button>
        </div>

        <div class="catalog" id="catalog">
            <!-- Tazas -->
            <div class="product-card" data-category="tazas">
                <div class="product-image">
                    <img src="https://www.duchos.com.ar/images/sl_0016_Art.tazapolimero.jpg.webp" alt="Taza Blanca">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Taza Clásica Blanca</h3>
                    <p class="product-description">Taza de cerámica de 11oz, perfecta para sublimación de alta calidad. Apta para microondas y lavavajillas.</p>
                    <div class="product-price">$2.500</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <div class="product-card" data-category="tazas">
                <div class="product-image">
                    <img src="https://www.dataprint.com.ar/wp-content/uploads/2021/04/taza-magica-para-sublimar.jpg" alt="Taza Mágica">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Taza Mágica</h3>
                    <p class="product-description">Taza que cambia de color con líquidos calientes. Efecto sorpresa garantizado. 11oz.</p>
                    <div class="product-price">$3.800</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <div class="product-card" data-category="tazas">
                <div class="product-image">
                    <img src="https://www.dataprint.com.ar/wp-content/uploads/2021/11/Taza-de-porcelana-interior-y-asa-color-1.jpg" alt="Taza Interior Color">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Taza Interior Color</h3>
                    <p class="product-description">Taza blanca con interior de color. Disponible en varios colores. 11oz.</p>
                    <div class="product-price">$2.800</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <!-- Remeras -->
            <div class="product-card" data-category="remeras">
                <div class="product-image">
                    <img src="https://f.fcdn.app/imgs/ed79bf/www.textilshop.com.uy/tex/1210/original/catalogo/500041.bco500041.bco1/2000-2000/remera-sublimable-unisex-blanco-remera-sublimable-unisex-blanco.jpg" alt="Remera Blanca">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Remera Blanca Premium</h3>
                    <p class="product-description">Remera de algodón 100% poliéster para sublimación. Todos los talles disponibles.</p>
                    <div class="product-price">$5.500</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <div class="product-card" data-category="remeras">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1583743814966-8936f5b7be1a?w=500&q=80" alt="Remera Deportiva">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Remera Deportiva</h3>
                    <p class="product-description">Tela deportiva transpirable ideal para diseños coloridos. Secado rápido.</p>
                    <div class="product-price">$6.200</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <div class="product-card" data-category="remeras">
                <div class="product-image">
                    <img src="https://sistemacontinuo.com.ar/wp-content/uploads/2016/05/5290-ab6-Remera-Hombre-Manga-Larga-Sublimable.jpg" alt="Remera Manga Larga">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Remera Manga Larga</h3>
                    <p class="product-description">Remera de manga larga para sublimación. Perfecta para diseños extensos.</p>
                    <div class="product-price">$6.800</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <!-- Llaveros -->
            <div class="product-card" data-category="llaveros">
                <div class="product-image">
                    <img src="https://http2.mlstatic.com/D_NQ_NP_861322-MLA28011572737_082018-O.webp" alt="Llavero Rectangular">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Llavero Rectangular</h3>
                    <p class="product-description">Llavero de MDF rectangular 6x4cm. Doble faz para sublimar. Incluye argolla.</p>
                    <div class="product-price">$800</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <div class="product-card" data-category="llaveros">
                <div class="product-image">
                    <img src="https://acdn-us.mitiendanube.com/stores/003/172/283/products/foto11-4c47d3103ae567a71b16842697849788-640-0.jpg" alt="Llavero Circular">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Llavero Circular</h3>
                    <p class="product-description">Llavero redondo de 5cm de diámetro. MDF de alta calidad con argolla metálica.</p>
                    <div class="product-price">$800</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <div class="product-card" data-category="llaveros">
                <div class="product-image">
                    <img src="https://acdn-us.mitiendanube.com/stores/003/172/283/products/corazon1-b2aca6f7cc5581c33116842698341746-1024-1024.jpg" alt="Llavero Corazón">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Llavero Corazón</h3>
                    <p class="product-description">Llavero en forma de corazón. Ideal para regalos románticos. Doble faz.</p>
                    <div class="product-price">$900</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>

            <div class="product-card" data-category="llaveros">
                <div class="product-image">
                    <img src="https://acdn-us.mitiendanube.com/stores/001/609/296/products/011-fdcbe1e69274ca77cf16323436510820-1024-1024.jpg" alt="Llavero Acrílico">
                </div>
                <div class="product-info">
                    <h3 class="product-name">Llavero Acrílico</h3>
                    <p class="product-description">Llavero de acrílico transparente premium. Acabado brillante profesional.</p>
                    <div class="product-price">$1.200</div>
                    <button class="product-btn">Consultar</button>
                </div>
            </div>
        </div>

        <footer>
            <p>📞 Contacto: 3718523532 | ✉️ info@sublinex.com</p>
            <p>📍 Riacho He-Hé, Formosa, Argentina</p>
        </footer>
    </div>

    <script>
        function filterProducts(category) {
            const products = document.querySelectorAll('.product-card');
            const buttons = document.querySelectorAll('.filter-btn');
            
            buttons.forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            
            products.forEach(product => {
                if (category === 'todos' || product.dataset.category === category) {
                    product.classList.remove('hidden');
                } else {
                    product.classList.add('hidden');
                }
            });
        }

        // Animación de entrada para las tarjetas
        window.addEventListener('load', () => {
            const cards = document.querySelectorAll('.product-card');
            cards.forEach((card, index) => {
                card.style.animationDelay = `${index * 0.1}s`;
            });
        });
    </script>
<!-- Botón flotante de WhatsApp -->
<a href="https://wa.me/5493718523532" class="whatsapp-float" target="_blank" aria-label="Contactar por WhatsApp">
  <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp" />
</a>

<style>
  /* Botón flotante de WhatsApp (esquina inferior izquierda) */
  .whatsapp-float {
    position: fixed;
    bottom: 20px;
    left: 20px;
    width: 60px;
    height: 60px;
    z-index: 1000;
    background-color: #25D366;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    text-decoration: none;
  }

  .whatsapp-float img {
    width: 35px;
    height: 35px;
  }

  .whatsapp-float:hover {
    transform: scale(1.1);
    box-shadow: 0 6px 16px rgba(0,0,0,0.3);
  }

  /* Opcional: cambia el color si querés adaptarlo a tu paleta */
  .whatsapp-float:hover {
    background-color: #1EBE5E; /* tono más oscuro al pasar el mouse */
  }

  @media (max-width: 768px) {
    .whatsapp-float {
      width: 50px;
      height: 50px;
      bottom: 15px;
      left: 15px;
    }
    .whatsapp-float img {
      width: 30px;
      height: 30px;
    }
  }
</style>
</body>
</html>