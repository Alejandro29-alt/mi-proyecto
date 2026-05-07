<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CV Profesional - David Alejandro</title>
    <style>
        /* Fondo Adaptado para CV Profesional */
        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #e9ecef;
            /* Fondo con degradado y patrón profesional */
            background-image: radial-gradient(#d1d1d1 0.5px, #f4f7f6 0.5px);
            background-size: 20px 20px;
            color: #2d3436;
        }

        /* Barra de Navegación Moderna */
        nav {
            background-color: #2c3e50;
            padding: 15px;
            position: sticky;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: center;
            gap: 15px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
            flex-wrap: wrap;
        }

        nav a {
            color: #ecf0f1;
            text-decoration: none;
            font-weight: 500;
            font-size: 0.9rem;
            text-transform: uppercase;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #3498db;
        }

        /* Contenedor Tipo Hoja de Vida */
        .container {
            max-width: 900px;
            margin: 30px auto;
            background: #ffffff;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.08);
        }

        header {
            text-align: center;
            border-bottom: 3px solid #2c3e50;
            padding-bottom: 20px;
            margin-bottom: 30px;
        }

        .profile-img {
            border-radius: 50%;
            border: 4px solid #2c3e50;
            margin-bottom: 15px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        /* Secciones con estilo de tarjeta */
        section {
            margin-bottom: 30px;
            padding: 20px;
            background: #f8f9fa;
            border-left: 5px solid #2c3e50;
            border-radius: 4px;
        }

        h2 {
            color: #2c3e50;
            margin-top: 0;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Video Responsivo */
        .video-container {
            position: relative;
            padding-bottom: 56.25%; /* Relación 16:9 */
            height: 0;
            overflow: hidden;
            max-width: 100%;
            background: #000;
            border-radius: 8px;
            margin: 20px 0;
        }

        .video-container iframe, .video-container video {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }

        /* Adaptabilidad Móvil */
        @media (max-width: 600px) {
            .container {
                margin: 10px;
                padding: 20px;
            }
            nav {
                flex-direction: row;
                font-size: 0.8rem;
            }
        }
    </style>
</head>
<body>

<nav id="menu">
    <a href="#Presentacion">Perfil</a>
    <a href="#Generales">Datos</a>
    <a href="#Academico">Estudios</a>
    <a href="#Laborales">Experiencia</a>
    <a href="#Hobbies">Hobbies</a>
    <a href="#Referencias">Referencias</a>
</nav>

<div class="container">
    <header>
        <img src="imagenes/Captura.PNG" alt="David Alejandro" width="150" height="150" class="profile-img">
        <h1 style="margin: 0; color: #2c3e50;">DAVID ALEJANDRO ORDÓÑEZ ITZOL</h1>
        <p style="color: #7f8c8d; font-size: 1.2rem;">Bachiller en Computación</p>
    </header>

    <section id="Presentacion">
        <h2>Sobre Mí</h2>
        <p>Soy un joven con alta capacidad de adaptación y resiliencia. Poseo habilidades para la resolución de conflictos bajo presión y una excelente fluidez para la comunicación en público.</p>
        
        <!-- Video Profesional de Ejemplo -->
        <div class="video-container">
            <!-- URL de video profesional (puedes cambiarla por tu propio video) -->
            <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" allowfullscreen></iframe>
        </div>
        <p style="text-align: center; font-size: 0.9rem; color: #636e72;"><i>Haz clic para ver mi videopresentación profesional.</i></p>
    </section>

    <section id="Generales">
        <h2>Datos Personales</h2>
        <table style="width: 100%; border-collapse: collapse;">
            <tr><td><strong>📍 Dirección:</strong></td><td>Condominio El Bosque, Z. 10 Villa Nueva</td></tr>
            <tr><td><strong>📞 Teléfono:</strong></td><td>+502 4250 0815</td></tr>
            <tr><td><strong>📧 Email:</strong></td><td>alejandroitzol030@gmail.com</td></tr>
            <tr><td><strong>🎂 Edad:</strong></td><td>17 años</td></tr>
        </table>
    </section>

    <section id="Academico">
        <h2>Formación Académica</h2>
        <ul>
            <li><strong>Bachillerato:</strong> Instituto Profesional de Computación</li>
            <li><strong>Básico:</strong> Colegio José Milla y Vidaurre</li>
            <li><strong>Primaria:</strong> IMB-PC</li>
        </ul>
    </section>

    <section id="Laborales">
        <h2>Experiencia Laboral</h2>
        <p><strong>Instalador de Contadores | Empresa ELSA</strong></p>
        <p><i>Periodo: 2 meses</i></p>
        <p>Responsable de la instalación técnica y mantenimiento básico de equipos de medición.</p>
    </section>

    <section id="Hobbies">
        <h2>Intereses y Hobbies</h2>
        <p>Deportes (Fútbol y Básquetbol), Tecnología y Multimedia.</p>
        <!-- Audio Profesional -->
        <p>Mensaje de voz:</p>
        <audio controls style="width: 100%;">
            <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" type="audio/mpeg">
        </audio>
    </section>

    <section id="Referencias" style="border-left-color: #3498db;">
        <h2>Referencias Personales</h2>
        <div style="display: flex; justify-content: space-around; flex-wrap: wrap; gap: 20px;">
            <div>
                <p><strong>Elsa Itzol</strong><br>Relación: Madre<br>Tel: 5685 9461</p>
            </div>
            <div>
                <p><strong>Emerson Ordóñez</strong><br>Relación: Padre<br>Tel: 5665 0815</p>
            </div>
        </div>
    </section>

    <footer style="text-align: center; color: #95a5a6; font-size: 0.8rem;">
        <p>© 2024 David Alejandro Ordóñez - Todos los derechos reservados</p>
        <a href="#menu" style="color: #3498db; text-decoration: none;">↑ Volver arriba</a>
    </footer>
</div>

</body>
</html>
