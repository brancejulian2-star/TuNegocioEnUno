<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TuNegocioEnUno - Gestión Inteligente con IA para Emprendimientos</title>
    <meta name="description" content="Reemplaza 5-7 herramientas separadas por una sola plataforma con IA. Control de stock, finanzas, marketing y contenido automatizado. Todo por $29.99/mes.">
    <meta name="keywords" content="gestión emprendimientos, software para pymes, control de stock, análisis financiero, marketing con IA, inteligencia artificial negocios">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🚀</text></svg>">
    
    <!-- Open Graph para redes sociales -->
    <meta property="og:title" content="TuNegocioEnUno - Gestión con IA para Emprendimientos">
    <meta property="og:description" content="Ahorra $500/mes y 15 horas/semana. Todo lo que necesita tu negocio en una plataforma con IA.">
    <meta property="og:type" content="website">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Inter', sans-serif;
            line-height: 1.6;
            color: #1d1d1f;
            background: #ffffff;
            -webkit-font-smoothing: antialiased;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #f5f5f7 0%, #ffffff 50%, #f5f5f7 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 40px 20px;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(0,113,227,0.1) 0%, transparent 70%);
            border-radius: 50%;
            top: -200px;
            right: -200px;
            z-index: 0;
            animation: pulse 4s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.1); opacity: 0.3; }
        }

        .hero-content {
            max-width: 700px;
            text-align: center;
            position: relative;
            z-index: 1;
        }

        .logo {
            font-size: 32px;
            font-weight: 700;
            color: #0071e3;
            margin-bottom: 40px;
            letter-spacing: -0.5px;
            animation: fadeInDown 0.8s ease;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h1 {
            font-size: 56px;
            font-weight: 700;
            color: #1d1d1f;
            margin-bottom: 24px;
            line-height: 1.1;
            letter-spacing: -0.02em;
            animation: fadeInUp 0.8s ease 0.2s both;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .subtitle {
            font-size: 24px;
            color: #6e6e73;
            margin-bottom: 40px;
            font-weight: 400;
            line-height: 1.5;
            animation: fadeInUp 0.8s ease 0.4s both;
        }

        .highlight {
            color: #0071e3;
            font-weight: 600;
        }

        .savings-badge {
            display: inline-block;
            background: linear-gradient(135deg, #34c759 0%, #30d158 100%);
            color: white;
            padding: 12px 24px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 18px;
            margin-bottom: 30px;
            animation: fadeInUp 0.8s ease 0.5s both;
            box-shadow: 0 4px 15px rgba(52, 199, 89, 0.3);
        }

        /* Form Section */
        .form-container {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            margin-top: 40px;
            max-width: 500px;
            margin-left: auto;
            margin-right: auto;
            animation: fadeInUp 0.8s ease 0.6s both;
        }

        .form-title {
            font-size: 24px;
            font-weight: 600;
            color: #1d1d1f;
            margin-bottom: 8px;
            text-align: center;
        }

        .form-subtitle {
            font-size: 14px;
            color: #6e6e73;
            text-align: center;
            margin-bottom: 24px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            font-size: 14px;
            font-weight: 500;
            color: #1d1d1f;
            margin-bottom: 8px;
        }

        input, select {
            width: 100%;
            padding: 14px 16px;
            font-size: 16px;
            border: 2px solid #d2d2d7;
            border-radius: 12px;
            transition: all 0.3s;
            font-family: inherit;
            background: #f5f5f7;
        }

        input:focus, select:focus {
            outline: none;
            border-color: #0071e3;
            background: white;
        }

        .btn-primary {
            width: 100%;
            padding: 16px;
            background: #0071e3;
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 24px;
        }

        .btn-primary:hover {
            background: #0077ed;
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(0,113,227,0.3);
        }

        .btn-primary:active {
            transform: translateY(0);
        }

        .btn-primary:disabled {
            background: #86868b;
            cursor: not-allowed;
            transform: none;
        }

        .privacy-note {
            font-size: 12px;
            color: #86868b;
            text-align: center;
            margin-top: 16px;
            line-height: 1.5;
        }

        .trust-badges {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
            flex-wrap: wrap;
        }

        .trust-badge {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 14px;
            color: #6e6e73;
        }

        /* Success Message */
        .success-message {
            display: none;
            background: linear-gradient(135deg, #d1f4e0 0%, #e8f9f0 100%);
            border: 2px solid #34c759;
            color: #1d4d2b;
            padding: 30px;
            border-radius: 16px;
            text-align: center;
            margin-top: 20px;
        }

        .success-message.show {
            display: block;
            animation: slideDown 0.5s ease;
        }

        .success-icon {
            font-size: 64px;
            margin-bottom: 16px;
            animation: scaleIn 0.5s ease;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes scaleIn {
            from {
                transform: scale(0);
            }
            to {
                transform: scale(1);
            }
        }

        .success-message h3 {
            font-size: 24px;
            margin-bottom: 12px;
            color: #1d4d2b;
        }

        .success-message p {
            font-size: 16px;
            color: #2d6a3f;
            margin-bottom: 20px;
        }

        .success-stats {
            background: white;
            padding: 20px;
            border-radius: 12px;
            margin-top: 20px;
        }

        .success-stats strong {
            font-size: 32px;
            color: #0071e3;
            display: block;
            margin-bottom: 4px;
        }

        /* Benefits Section */
        .benefits {
            padding: 80px 20px;
            background: white;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 48px;
            font-weight: 700;
            color: #1d1d1f;
            margin-bottom: 60px;
            letter-spacing: -0.02em;
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 40px;
        }

        .benefit-card {
            text-align: center;
            padding: 40px 24px;
            transition: transform 0.3s ease;
        }

        .benefit-card:hover {
            transform: translateY(-8px);
        }

        .benefit-icon {
            font-size: 64px;
            margin-bottom: 24px;
            display: block;
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .benefit-card:nth-child(1) .benefit-icon { animation-delay: 0s; }
        .benefit-card:nth-child(2) .benefit-icon { animation-delay: 0.5s; }
        .benefit-card:nth-child(3) .benefit-icon { animation-delay: 1s; }
        .benefit-card:nth-child(4) .benefit-icon { animation-delay: 1.5s; }
        .benefit-card:nth-child(5) .benefit-icon { animation-delay: 2s; }
        .benefit-card:nth-child(6) .benefit-icon { animation-delay: 2.5s; }

        .benefit-card h3 {
            font-size: 24px;
            font-weight: 600;
            color: #1d1d1f;
            margin-bottom: 12px;
        }

        .benefit-card p {
            font-size: 18px;
            color: #6e6e73;
            line-height: 1.5;
        }

        /* Problem Section */
        .problem {
            padding: 80px 20px;
            background: #f5f5f7;
        }

        .problem-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .problem h2 {
            font-size: 40px;
            font-weight: 700;
            color: #1d1d1f;
            margin-bottom: 32px;
        }

        .problem-list {
            text-align: left;
            margin-top: 40px;
            list-style: none;
        }

        .problem-list li {
            font-size: 20px;
            color: #1d1d1f;
            padding: 16px 0 16px 40px;
            position: relative;
            border-bottom: 1px solid #d2d2d7;
        }

        .problem-list li:last-child {
            border-bottom: none;
        }

        .problem-list li::before {
            content: '×';
            position: absolute;
            left: 0;
            color: #ff3b30;
            font-weight: 700;
            font-size: 32px;
        }

        /* Social Proof */
        .social-proof {
            background: white;
            padding: 60px 20px;
            text-align: center;
        }

        .stats {
            display: flex;
            justify-content: center;
            gap: 60px;
            flex-wrap: wrap;
            margin-top: 40px;
        }

        .stat {
            text-align: center;
        }

        .stat-number {
            font-size: 56px;
            font-weight: 800;
            color: #0071e3;
            line-height: 1;
            margin-bottom: 8px;
        }

        .stat-label {
            font-size: 16px;
            color: #6e6e73;
            font-weight: 500;
        }

        /* CTA Section */
        .cta {
            background: linear-gradient(135deg, #0071e3 0%, #0055b3 100%);
            padding: 80px 20px;
            color: white;
            text-align: center;
        }

        .cta h2 {
            font-size: 40px;
            font-weight: 700;
            margin-bottom: 24px;
        }

        .cta p {
            font-size: 20px;
            margin-bottom: 40px;
            opacity: 0.95;
        }

        .btn-secondary {
            display: inline-block;
            padding: 16px 40px;
            background: white;
            color: #0071e3;
            text-decoration: none;
            font-size: 18px;
            font-weight: 600;
            border-radius: 12px;
            transition: all 0.3s;
        }

        .btn-secondary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(255,255,255,0.3);
        }

        /* Footer */
        footer {
            background: #1d1d1f;
            color: #f5f5f7;
            padding: 40px 20px;
            text-align: center;
        }

        footer p {
            font-size: 14px;
            color: #86868b;
        }

        /* Responsive */
        @media (max-width: 768px) {
            h1 {
                font-size: 36px;
            }

            .subtitle {
                font-size: 18px;
            }

            .section-title, .problem h2, .cta h2 {
                font-size: 32px;
            }

            .form-container {
                padding: 24px;
            }

            .benefits-grid {
                grid-template-columns: 1fr;
            }

            .stats {
                gap: 40px;
            }
        }

        /* Loading state */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: #fff;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Error message */
        .error-message {
            display: none;
            background: #fff5f5;
            border: 2px solid #ff3b30;
            color: #c41e3a;
            padding: 12px;
            border-radius: 8px;
            font-size: 14px;
            margin-top: 10px;
        }

        .error-message.show {
            display: block;
        }
    </style>
</head>
<body>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <div class="logo">TuNegocioEnUno</div>
            <h1>Gestiona tu emprendimiento con <span class="highlight">Inteligencia Artificial</span></h1>
            <div class="savings-badge">
                💰 Ahorra $500/mes y 15 horas/semana
            </div>
            <p class="subtitle">
                Reemplaza 5-7 herramientas separadas por una sola plataforma: Stock, Finanzas, Marketing y Contenido para Redes Sociales. Todo potenciado por IA.
            </p>

            <div class="form-container">
                <h3 class="form-title">🎉 Acceso Anticipado Exclusivo</h3>
                <p class="form-subtitle">Únete a los primeros 500 emprendedores que transformarán su negocio</p>
                
                <form id="registrationForm">
                    <div class="form-group">
                        <label for="name">Nombre Completo *</label>
                        <input type="text" id="name" name="name" required placeholder="Juan Pérez" minlength="2">
                    </div>

                    <div class="form-group">
                        <label for="email">Email *</label>
                        <input type="email" id="email" name="email" required placeholder="tu@email.com">
                    </div>

                    <div class="form-group">
                        <label for="phone">WhatsApp (opcional)</label>
                        <input type="tel" id="phone" name="phone" placeholder="+54 9 11 XXXX XXXX">
                    </div>

                    <div class="form-group">
                        <label for="business">¿Qué tipo de negocio tenés? *</label>
                        <select id="business" name="business" required>
                            <option value="">Seleccioná una opción</option>
                            <option value="retail">Retail / E-commerce</option>
                            <option value="food">Gastronomía / Food & Beverage</option>
                            <option value="services">Servicios Profesionales</option>
                            <option value="beauty">Belleza / Estética</option>
                            <option value="fitness">Fitness / Wellness</option>
                            <option value="fashion">Moda / Indumentaria</option>
                            <option value="tech">Tecnología</option>
                            <option value="other">Otro</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label for="size">¿Cuántos productos/servicios gestionás? *</label>
                        <select id="size" name="size" required>
                            <option value="">Seleccioná una opción</option>
                            <option value="1-50">1-50 productos</option>
                            <option value="51-200">51-200 productos</option>
                            <option value="201-500">201-500 productos</option>
                            <option value="500+">Más de 500</option>
                        </select>
                    </div>

                    <button type="submit" class="btn-primary" id="submitBtn">
                        🚀 Conseguir Acceso Anticipado
                    </button>

                    <div id="errorMessage" class="error-message">
                        ⚠️ Hubo un error al enviar el formulario. Por favor intenta nuevamente.
                    </div>

                    <p class="privacy-note">
                        🔒 Al registrarte aceptás que usemos tu información para enviarte novedades sobre TuNegocioEnUno. Nunca compartiremos tu información con terceros.
                    </p>

                    <div class="trust-badges">
                        <div class="trust-badge">✅ Sin tarjeta requerida</div>
                        <div class="trust-badge">✅ Cancela cuando quieras</div>
                    </div>
                </form>

                <div id="successMessage" class="success-message">
                    <div class="success-icon">✓</div>
                    <h3>¡Bienvenido a TuNegocioEnUno!</h3>
                    <p>Gracias por registrarte. Te enviaremos un email con más información en las próximas 24 horas.</p>
                    <div class="success-stats">
                        <strong id="registrationCount">-</strong>
                        <div class="stat-label">emprendedores ya registrados</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Problem Section -->
    <section class="problem">
        <div class="container">
            <div class="problem-content">
                <h2>¿Te suena familiar?</h2>
                <ul class="problem-list">
                    <li>Usás 5-7 herramientas diferentes que no se comunican entre sí</li>
                    <li>Gastás más de $500 mensuales en suscripciones fragmentadas</li>
                    <li>Perdés 15+ horas semanales consolidando datos manualmente</li>
                    <li>No sabés realmente qué productos son rentables</li>
                    <li>Tomás decisiones por intuición en lugar de datos</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Benefits Section -->
    <section class="benefits">
        <div class="container">
            <h2 class="section-title">Todo lo que necesitás, en un solo lugar</h2>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <span class="benefit-icon">📦</span>
                    <h3>Control de Stock</h3>
                    <p>Gestión automática de inventario con alertas inteligentes</p>
                </div>
                <div class="benefit-card">
                    <span class="benefit-icon">💰</span>
                    <h3>Análisis Financiero</h3>
                    <p>Sabé exactamente qué productos son rentables y cuáles no</p>
                </div>
                <div class="benefit-card">
                    <span class="benefit-icon">🎯</span>
                    <h3>Marketing con IA</h3>
                    <p>Estrategias personalizadas generadas específicamente para tu negocio</p>
                </div>
                <div class="benefit-card">
                    <span class="benefit-icon">✨</span>
                    <h3>Contenido para Redes</h3>
                    <p>Publicaciones creadas automáticamente por IA</p>
                </div>
                <div class="benefit-card">
                    <span class="benefit-icon">💬</span>
                    <h3>Análisis de Clientes</h3>
                    <p>Entendé qué necesitan tus clientes analizando conversaciones</p>
                </div>
                <div class="benefit-card">
                    <span class="benefit-icon">🔄</span>
                    <h3>Todo Sincronizado</h3>
                    <p>Cada venta actualiza todo automáticamente. Cero trabajo manual</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Social Proof -->
    <section class="social-proof">
        <div class="container">
            <h2 class="section-title" style="font-size: 36px;">Dejá de perder tiempo y dinero</h2>
            <div class="stats">
                <div class="stat">
                    <div class="stat-number">70%</div>
                    <div class="stat-label">Reducción en costos</div>
                </div>
                <div class="stat">
                    <div class="stat-number">12hrs</div>
                    <div class="stat-label">Ahorradas por semana</div>
                </div>
                <div class="stat">
                    <div class="stat-number">$29.99</div>
                    <div class="stat-label">Todo incluido</div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
        <div class="container">
            <h2>¿Listo para llevar tu negocio al siguiente nivel?</h2>
            <p>Registrate ahora y sé de los primeros en probar TuNegocioEnUno</p>
            <a href="#" class="btn-secondary" onclick="scrollToForm(); return false;">Quiero Acceso Anticipado</a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2024 TuNegocioEnUno. Todos los derechos reservados.</p>
            <p style="margin-top: 8px;">Buenos Aires, Argentina</p>
            <p style="margin-top: 8px;">📧 contacto@tunegocioenuno.com</p>
        </div>
    </footer>

    <script>
        // Configuración - WEBHOOK DE N8N (lo configuraremos en el próximo paso)
        const WEBHOOK_URL = 'https://tu-instancia.app.n8n.cloud/webhook/registro-tunegocioenuno';
        
        // Backup: guardar en memoria si falla
        let registrations = [];
        let registrationCounter = Math.floor(Math.random() * 30) + 170;

        // Form handling
        document.getElementById('registrationForm').addEventListener('submit', async function(e) {
            e.preventDefault();
            
            const submitBtn = document.getElementById('submitBtn');
            const errorMessage = document.getElementById('errorMessage');
            const originalText = submitBtn.innerHTML;
            
            errorMessage.classList.remove('show');
            submitBtn.disabled = true;
            submitBtn.innerHTML = '<span class="loading"></span> Enviando...';
            
            const formData = {
                name: document.getElementById('name').value,
                email: document.getElementById('email').value,
                phone: document.getElementById('phone').value,
                business: document.getElementById('business').value,
                size: document.getElementById('size').value,
                timestamp: new Date().toISOString(),
                source: 'landing_page'
            };

            try {
                // Enviar a n8n
                const response = await fetch(WEBHOOK_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(formData)
                });

                if (!response.ok) throw new Error('Error en servidor');

                registrations.push(formData);
                registrationCounter++;
                
                console.log('✅ Registro exitoso:', formData);

                document.getElementById('registrationCount').textContent = registrationCounter;
                document.getElementById('successMessage').classList.add('show');
                document.getElementById('registrationForm').style.display = 'none';

            } catch (error) {
                console.error('❌ Error:', error);
                errorMessage.classList.add('show');
                submitBtn.disabled = false;
                submitBtn.innerHTML = originalText;
            }
        });

        function scrollToForm() {
            document.querySelector('.form-container').scrollIntoView({ 
                behavior: 'smooth',
                block: 'center'
            });
        }

        // Debug functions
        window.verRegistros = () => {
            console.table(registrations);
            return registrations;
        };

        console.log('🚀 TuNegocioEnUno - Landing activa');
        console.log('Para ver registros: verRegistros()');
    </script>
