# Página Web

Para la visualización de extracción de datos externa utilizamos un servidor web en el cual editamos sus atributos HTTPS para programar una interfaz web personalizada asemejando a la de una universidad. Los archivos de visualización se cargaron al servidor para reemplazar los predeterminados por Cisco. Aquí una lista de los archivos necesarios para recrear la página.

- `index.html` (principal)
- `login.css`
- `login.js`
- `home.html`
- `home.css`
- `home.js`

## Estructura de página:

```
dan.net
	=> login
		=> index.html
		=> login.css
		=> login.js
	=> home
		=> home.html
		=> home.css
		=> home.js
```

Debido a los permisos de Cisco no es posible tener una estructura de página por carpetas para su segmentación, por lo cual debemos subir todos los archivos a un mismo repositorio y cambiar el direccionamiento de archivos.

La página también incluye dos imágenes (fondo e icono) para una representación más fiel y estética.

Aquí dejamos los snippets de los códigos.

### index.html:

```html
<!DOCTYPE html>
<html>
   <head>
       <meta charset="utf-8" />
       <meta http-equiv="X-UA-Compatible" content="IE=edge" />
       <title>User Login</title>
       <meta name="description" content="" />
       <meta name="viewport" content="width=device-width, initial-scale=1" />
       <link rel="stylesheet" href="login.css" />
       <link rel="preconnect" href="https://fonts.googleapis.com">
       <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
       <link href="https://fonts.googleapis.com/css2?family=Jacquard+24&display=swap" rel="stylesheet">
   </head>
   <body>
       <div class="main-container">
           <header>
               <h1>Universidad de La Sabana</h1>
           </header>
           <div class="form-container">
               <div class="heading">Welcome</div>
               <!-- Resto del código omitido por brevedad -->
           </div>
           <div id="alert" class="alert_red">
               <!-- Resto del código omitido por brevedad -->
           </div>
       </div>
       <div class="background">
           <img src="image.jpg" alt="Background Image" style="width: 100%; height: 100%; object-fit: cover;">
       </div>
       <script src="login.js" async defer></script>
   </body>
</html>
```

### login.css:

```css
/* MAIN COMPONENT STYLING */
body, html {
   margin: 0;
   padding: 0;
   box-sizing: border-box;
   -webkit-font-smoothing: antialiased;
}


*,
*::before,
*::after {
   box-sizing: inherit;
}


body {
   min-height: 100vh;
   display: flex;
   justify-content: center;
   align-items: center;
   flex-direction: column;
}


.main-container {
   width: 100%;
   min-height: 100vh;
   display: flex;
   justify-content: center;
   align-items: center;
   flex-direction: column;
}


h1 {
   font-size: 4em;
   font-weight: bold;
   margin: 20px 0px;
   font-family: 'Times New Roman', Times, serif;
   color: white;
}


h2 {
   font-size: 2.5em;
   font-family: Arial, sans-serif;
   color: white;
   margin: 0px;
}


h3 {
   font-size: 1.2em;
   font-family: Arial, sans-serif;
   color: white;
   margin: 0px;
}


h4 {
   font-size: 0.9em;
   font-family: Arial, sans-serif;
   color: white;
   margin: 0px;
   margin: 8px 0 12px 0;
}


.link {
   font-size: 11px;
   color: #0099ff;
   text-decoration: none;
   cursor: pointer;
}


/* MAIN FORM STYLING */
.form-container {
   font-family: sans-serif;
   max-width: 560px; /* Adjust this value as needed */
   min-width: 380px;
   width: 80%; /* Add this to make the form container responsive */
   background: #F8F9FD;
   background: linear-gradient(0deg, rgb(255, 255, 255) 0%, rgb(244, 247, 251) 100%);
   border-radius: 40px;
   padding: 25px 35px;
   border: 5px solid rgb(255, 255, 255);
   box-shadow: rgba(133, 189, 215, 0.8784313725) 0px 30px 30px -20px;
   margin: 20px auto;
   text-align: center;
   position: relative;
   z-index: 2;
}


.heading {
   font-weight: 900;
   font-size: 30px;
   color: rgb(14, 89, 150);
   background: -webkit-linear-gradient(45deg, #012169 0%, rgb(18, 177, 209) 100%);
   background-clip: inherit;
   -webkit-background-clip: text;
   -webkit-text-fill-color: transparent;
}


form {
   margin-top: 20px;
}


form input,
form select {
   width: calc(100% - 40px);
   background: white;
   border: none;
   padding: 15px 20px;
   border-radius: 20px;
   margin-top: 15px;
   box-shadow: #cff0ff 0px 10px 10px -5px;
}


form input::-moz-placeholder,
form select::-moz-placeholder  {
   color: rgb(170, 170, 170);
}


form input::placeholder,
form select::placeholder {
   color: rgb(170, 170, 170);
}


form input:focus,
form select:focus {
   outline: none;
   border: 2px solid #12B1D1;
   background: #e5fcff;
}


span {
   font-size: 11px;   
   display: block;
   margin-top: 10px;
   font-family: serif;
}


span a {
   font-size: 11px;
   color: #12B1D1;
   text-decoration: none;
}


.form-button {
   display: block;
   width: calc(100% - 40px);
   font-weight: bold;
   font-size: larger;
   background: linear-gradient(45deg, rgb(16, 137, 211) 0%, rgb(18, 177, 209) 100%);
   color: white;
   padding: 15px;
   margin: 20px auto;
   border-radius: 20px;
   box-shadow: rgba(133, 189, 215, 0.8784313725) 0px 20px 10px -15px;
   border: none;
   transition: all 0.2s ease-in-out;
}


.form-button:hover {
   transform: scale(1.03);
   box-shadow: rgba(133, 189, 215, 0.8784313725) 0px 23px 10px -20px;
}


.form-button:active {
   transform: scale(0.95);
   box-shadow: rgba(133, 189, 215, 0.8784313725) 0px 15px 10px -10px;
}


.form-button:disabled {
   background: #ccc; /* Change background color */
   color: #999; /* Change text color */
   box-shadow: none; /* Remove box shadow */
   cursor: not-allowed; /* Change cursor style */
}


.form-button:disabled:hover {
   transform: none; /* Remove hover effect */
   box-shadow: none; /* Remove hover box shadow */
}


.background {
   position: fixed;
   top: 0;
   left: 0;
   width: 100%;
   height: 100%;
   background-size: cover;
   background-position: center;
   z-index: -1;
}


.alert_red {
   font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
   width: 320px;
   padding: 12px;
   display: none; /* Initially hide the alert */
   flex-direction: row;
   align-items: center;
   justify-content: start;
   background: #EF665B;
   border-radius: 8px;
   box-shadow: 0px 0px 5px -3px #111;
   position: fixed; /* Fixed positioning to stick to the top */
   top: 30px; /* Align to the top */
   left: 50%; /* Center horizontally */
   transform: translateX(-50%); /* Center horizontally */
   animation: slideDown 0.5s ease forwards; /* Slide down animation */
}


@keyframes slideDown {
   from {
       transform: translate(-50%, -100%);
   }
   to {
       transform: translate(-50%, 0);
   }
}


.alert_text {
   width: 100%;
   display: flex;
   justify-content: left;
   flex-direction: column;
}


.alert__icon {
   width: 20px;
   height: 20px;
   transform: translateY(-2px);
   margin-right: 14px;
}


.alert__icon path {
   fill: #fff;
}


.alert__title {
   font-weight: bold;
   font-size: 14px;
   color: #fff;
   margin-bottom: 8px;
}


.alert__subtitle {
   font-weight: 500;
   font-size: 10px;
   color: #fff;
}


.alert__close {
   width: 20px;
   height: 20px;
   cursor: pointer;
   margin-left: auto;
}


.alert__close path {
   fill: #fff;
}

```

### login.js:

```javascript
function showConfirmation() {
   let modal = document.getElementById("alert");
   modal.style.display = "flex";
}


function hideConfirmation() {
   let modal = document.getElementById("alert");
   modal.style.display = "none";
}


let wrong_attempts = 0


function submitHandle(event) {
   event.preventDefault();
   console.log("Form submitted!");
   document.getElementById("failed").innerText = "Failed attempts: ";


   const username = document.getElementById("username").value;
   const password = document.getElementById("password").value;


   if (username !== "admin" || password !== "cisco") {
       wrong_attempts += 1;
       document.getElementById("failed").innerText += " " + wrong_attempts;
       showConfirmation();
   } else {
       window.location.href = "home.html";
   }
}


const loginForm = document.getElementById('loginForm');


loginForm.addEventListener('submit', submitHandle);

```

### home.html:

```html
<!DOCTYPE html>
<html>
   <head>
       <meta charset="utf-8">
       <meta http-equiv="X-UA-Compatible" content="IE=edge">
       <title>Home</title>
       <meta name="description" content="">
       <meta name="viewport" content="width=device-width, initial-scale=1">
       <link rel="stylesheet" href="home.css">
   </head>
   <body>
       <div class="main-container">
           <div class="top-bar">
               <!-- Resto del código omitido por brevedad -->
           </div>
           <div class="content">
               <h1>WELCOME</h1>
           </div>
           <div class="background">
               <img src="image.jpg" alt="Background Image" style="width: 100%; height: 100%; object-fit: cover;">
           </div>
           <script src="home.js" async defer></script>
   </body>
</html>
```

### home.css:

```css
body {
   margin: 0px;
   display: flex;
   justify-content: flex-start;
   width: 100%;
   height: 100%;
   overflow: hidden;
}


.content {
   font-size: xx-large;
   color: white;
   display: flex;
   justify-content: center;
   align-items: center;
}


.main-container {
   background-color: transparent;
   background: transparent;
   justify-content: flex-start;
   width: 100%;
   height: 100%;
}


.background {
   position: fixed;
   top: 0;
   left: 0;
   width: 100%;
   height: 100%;
   background-size: cover;
   background-position: center;
   /* filter: blur(5px); */
   z-index: -1;
}


.top-bar {
   display: flex;
   justify-content: flex-end;
   align-items: baseline;
   padding: 24px 8px;
   width: 100%;
   min-height: 200px;
   color: white;
   background: linear-gradient(to bottom, rgba(0, 0, 0, 0.9), rgba(0, 0, 0, 0)); /* Black gradient for shadow effect */
   font-family: sans-serif;
   margin-bottom: 10px;
   filter: drop-shadow(0 0 5px rgba(0,0,0,.5));
}


.tops {
   color: white;
   font-size: 16px;
   text-decoration: underline;
   text-decoration-thickness: 1.5px; /* Adjust the thickness of the underline */
   text-underline-offset: 5px; /* Adjust the distance between the text and the underline */
   font-weight: bold;
   margin: 0px 10px;
   cursor: pointer;
}


#username {
   margin: 0px auto;
   font-weight: bold;
}


.logo-container {
   height: 100%;
   width: 36px;
   border-radius: 50%;
   background-color: darkcyan;
   padding: 2px;
}


img {
   display: block;
   width: 100%;
   height: auto;
}


.user-dropdown {
   width: 231px;
   margin-right: 20px;
}


.user-dropdown-toggle {
   cursor: pointer;
   display: flex;
   flex-direction: row;
   align-items: center;
   margin: 0px 10px 0px 20px;
   border-radius: 10px;
   padding: 4px 8px;
   background-color: darkcyan;
}


.user-dropdown-content {
   position: absolute;
   right: 10px;
   background-color: #3477ce;
   width: 200px;
   box-shadow: 0px 8px 16px 2px rgba(0, 0, 0, 0.886);
   z-index: 1;
   margin-top: 10px;
   margin-right: 30px;


}


.user-dropdown-content .user-option {
   padding: 12px 16px;
   cursor: pointer;
}


.user-dropdown:hover .user-dropdown-content {
   display: block;
}


.user-option:hover {
   background-color: #4ea4f0;
}
.matrix:hover .card:not(:hover) {
   filter: brightness(0.85); /* Darken other cards slightly when one card is hovered over */
}

```

### home.js:

```javascript
function goBack() {
   window.location.href = "index.html"
}
```

Bajo esta estructura podemos visualizar desde cualquier dispositivo conectado al access point la página web universitaria al buscar `dan.net` gracias a su previa configuración en el servidor DNS.

![Screen Shot 2024-05-04 at 11 58 32 AM](https://github.com/JsubToSky/Lab-3-RCD/assets/110404509/9270adc8-a127-425b-8432-377e22905100)

![Screen Shot 2024-05-04 at 12 24 09 PM](https://github.com/JsubToSky/Lab-3-RCD/assets/110404509/678c32db-230d-4193-8a80-d8d1ce99f819)



