<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Belleza Natural - Centro de Estética</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            color: #4a4a4a;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(135deg, #f5e6d3 0%, #e8d5c4 100%);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: #6b5b4a;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: #6b5b4a;
            text-decoration: none;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #a89080;
        }

        .menu-toggle {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: #6b5b4a;
            cursor: pointer;
        }

        section {
            max-width: 1200px;
            margin: 0 auto;
            padding: 4rem 2rem;
        }

        .hero {
            text-align: center;
            background: linear-gradient(135deg, #faf6f1 0%, #f0e8dd 100%);
            padding: 6rem 2rem;
        }

        .hero h1 {
            font-size: 2.5rem;
            color: #6b5b4a;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            color: #8a7a6a;
            margin-bottom: 2rem;
        }

        .cta-button {
            display: inline-block;
            background: #a89080;
            color: white;
            padding: 1rem 2.5rem;
            text-decoration: none;
            border-radius: 50px;
            transition: all 0.3s;
            font-size: 1.1rem;
        }

        .cta-button:hover {
            background: #8a7a6a;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .valores {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .valor-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
            transition: transform 0.3s;
        }

        .valor-card:hover {
            transform: translateY(-5px);
        }

        .valor-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        h2 {
            font-size: 2rem;
            color: #6b5b4a;
            margin-bottom: 2rem;
            text-align: center;
        }

        .about-content {
            background: white;
            padding: 3rem;
            border-radius: 15px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
        }

        .servicios-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .servicio-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
            transition: all 0.3s;
        }

        .servicio-card:hover {
            box-shadow: 0 5px 25px rgba(0,0,0,0.15);
            transform: translateY(-5px);
        }

        .servicio-card h3 {
            color: #6b5b4a;
            margin-bottom: 1rem;
        }

        .reservas-container {
            background: linear-gradient(135deg, #faf6f1 0%, #f0e8dd 100%);
            padding: 3rem;
            border-radius: 15px;
            text-align: center;
        }

        .reservas-options {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-top: 2rem;
            flex-wrap: wrap;
        }

        .reserva-option {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            flex: 1;
            min-width: 250px;
            max-width: 350px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
        }

        .contacto-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .info-item {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
        }

        .info-item h3 {
            color: #6b5b4a;
            margin-bottom: 1rem;
        }

        .mapa {
            margin-top: 2rem;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
        }

        footer {
            background: #6b5b4a;
            color: white;
            text-align: center;
            padding: 2rem;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-top: 1rem;
        }

        .social-links a {
            color: white;
            font-size: 1.5rem;
            text-decoration: none;
            transition: opacity 0.3s;
        }

        .social-links a:hover {
            opacity: 0.7;
        }

        .whatsapp-float {
            position: fixed;
            width: 60px;
            height: 60px;
            bottom: 30px;
            right: 30px;
            background: #25d366;
            color: white;
            border-radius: 50%;
            text-align: center;
            font-size: 30px;
            box-shadow: 2px 2px 10px rgba(0,0,0,0.3);
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            transition: all 0.3s;
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
        }

        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .nav-links {
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: #f5e6d3;
                flex-direction: column;
                padding: 1rem;
                display: none;
                box-shadow: 0 5px 10px rgba(0,0,0,0.1);
            }

            .nav-links.active {
                display: flex;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .valores {
                grid-template-columns: 1fr;
            }

            .servicios-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">✨ Belleza Natural</div>
            <button class="menu-toggle" onclick="toggleMenu()">☰</button>
            <ul class="nav-links" id="navLinks">
                <li><a href="#inicio" onclick="closeMenu()">Inicio</a></li>
                <li><a href="#nosotros" onclick="closeMenu()">Nosotros</a></li>
                <li><a href="#servicios" onclick="closeMenu()">Servicios</a></li>
                <li><a href="#reservas" onclick="closeMenu()">Reservas</a></li>
                <li><a href="#contacto" onclick="closeMenu()">Contacto</a></li>
            </ul>
        </nav>
    </header>

    <section id="inicio" class="hero">
        <h1>Tu bienestar, nuestra pasión</h1>
        <p>Centro de estética de barrio donde cuidamos de ti con profesionalidad y cercanía</p>
        <a href="#reservas" class="cta-button">Reserva tu cita</a>
        
        <div class="valores">
            <div class="valor-card">
                <div class="valor-icon">🤝</div>
                <h3>Cercanía</h3>
                <p>Trato personalizado y atención dedicada a cada cliente</p>
            </div>
            <div class="valor-card">
                <div class="valor-icon">⭐</div>
                <h3>Profesionalidad</h3>
                <p>Equipo cualificado con años de experiencia</p>
            </div>
            <div class="valor-card">
                <div class="valor-icon">💆</div>
                <h3>Bienestar</h3>
                <p>Tu relajación y satisfacción son nuestra prioridad</p>
            </div>
        </div>
    </section>

    <section id="nosotros">
        <h2>Sobre Nosotros</h2>
        <div class="about-content">
            <p style="font-size: 1.1rem; margin-bottom: 1rem;">
                Somos un centro de estética de barrio comprometido con tu bienestar y belleza. Con más de 10 años de experiencia en el sector, nos hemos convertido en un referente de confianza para nuestros clientes.
            </p>
            <p style="font-size: 1.1rem; margin-bottom: 1rem;">
                Nuestro equipo de profesionales cualificadas trabaja con los mejores productos y las técnicas más avanzadas para ofrecerte resultados visibles y duraderos.
            </p>
            <p style="font-size: 1.1rem;">
                Lo que nos hace diferentes es nuestro trato cercano y personalizado. Conocemos a cada uno de nuestros clientes, entendemos sus necesidades y adaptamos nuestros tratamientos para conseguir los mejores resultados. Porque para nosotros, no eres un número más, eres parte de nuestra familia.
            </p>
        </div>
    </section>

    <section id="servicios">
        <h2>Nuestros Servicios</h2>
        <div class="servicios-grid">
            <div class="servicio-card">
                <h3>💎 Tratamientos Faciales</h3>
                <p>Limpiezas profundas, hidratación, tratamientos antiedad y cuidados específicos para cada tipo de piel. Devolvemos la luminosidad y frescura a tu rostro.</p>
            </div>
            <div class="servicio-card">
                <h3>🌿 Tratamientos Corporales</h3>
                <p>Masajes relajantes, drenaje linfático, tratamientos reductores y reafirmantes. Cuida tu cuerpo con técnicas profesionales adaptadas a ti.</p>
            </div>
            <div class="servicio-card">
                <h3>✨ Depilación</h3>
                <p>Depilación con cera de calidad, técnicas láser y cuidados post-depilatorios. Piel suave y sin irritaciones con resultados duraderos.</p>
            </div>
            <div class="servicio-card">
                <h3>💅 Manicura y Pedicura</h3>
                <p>Cuidado completo de manos y pies, esmaltado tradicional y semipermanente, diseños personalizados. Uñas perfectas y saludables.</p>
            </div>
        </div>
        <p style="text-align: center; margin-top: 2rem; font-style: italic; color: #8a7a6a;">
            Consulta precios y disponibilidad contactando con nosotros. Ofrecemos bonos y packs especiales.
        </p>
    </section>

    <section id="reservas">
        <h2>Reserva tu Cita</h2>
        <div class="reservas-container">
            <p style="font-size: 1.1rem; margin-bottom: 2rem;">
                Elige la forma que más te convenga para solicitar tu cita. Estamos aquí para atenderte.
            </p>
            <div class="reservas-options">
                <div class="reserva-option">
                    <h3>📱 WhatsApp</h3>
                    <p>Reserva de forma rápida y sencilla por WhatsApp</p>
                    <a href="https://wa.me/34600000000" class="cta-button" style="margin-top: 1rem; display: inline-block;">Contactar</a>
                </div>
                <div class="reserva-option">
                    <h3>📞 Teléfono</h3>
                    <p>Llámanos y te asesoraremos personalmente</p>
                    <a href="tel:+34600000000" class="cta-button" style="margin-top: 1rem; display: inline-block;">Llamar</a>
                </div>
            </div>
            <p style="margin-top: 2rem; font-size: 0.95rem; color: #6b5b4a;">
                💚 Tu bienestar es nuestra prioridad. Trabajamos en un ambiente seguro, higiénico y acogedor.
            </p>
        </div>
    </section>

    <section id="contacto">
        <h2>Contacto</h2>
        <div class="contacto-info">
            <div class="info-item">
                <h3>📍 Dirección</h3>
                <p>Calle Mayor, 123<br>28001 Madrid</p>
            </div>
            <div class="info-item">
                <h3>🕒 Horario</h3>
                <p>Lunes a Viernes: 10:00 - 20:00<br>Sábados: 10:00 - 14:00<br>Domingos: Cerrado</p>
            </div>
            <div class="info-item">
                <h3>📞 Teléfono</h3>
                <p>+34 600 000 000</p>
            </div>
            <div class="info-item">
                <h3>✉️ Email</h3>
                <p>info@bellezanatural.es</p>
            </div>
        </div>
        <div class="mapa">
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3037.6266554162815!2d-3.7037902!3d40.4167754!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNDDCsDI1JzAwLjQiTiAzwrA0MicxMy42Ilc!5e0!3m2!1ses!2ses!4v1234567890" width="100%" height="400" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
        </div>
    </section>

    <footer>
        <p>&copy; 2024 Belleza Natural - Centro de Estética. Todos los derechos reservados.</p>
        <div class="social-links">
            <a href="https://facebook.com" target="_blank" title="Facebook">📘</a>
            <a href="https://instagram.com" target="_blank" title="Instagram">📷</a>
            <a href="https://wa.me/34600000000" target="_blank" title="WhatsApp">💬</a>
        </div>
    </footer>

    <a href="https://wa.me/34600000000" class="whatsapp-float" target="_blank" title="Contactar por WhatsApp">
        💬
    </a>

    <script>
        function toggleMenu() {
            const navLinks = document.getElementById('navLinks');
            navLinks.classList.toggle('active');
        }

        function closeMenu() {
            const navLinks = document.getElementById('navLinks');
            navLinks.classList.remove('active');
        }

        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
    </script>
</body>
</html>
