<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Kings Designs</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
background:#0d1b2a;
color:white;
}

/* NAVBAR */

nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 60px;
background:#1b263b;
}

.logo{
font-size:24px;
font-weight:bold;
color:#f5c542;
}

nav ul{
display:flex;
list-style:none;
}

nav ul li{
margin-left:20px;
}

nav ul li a{
text-decoration:none;
color:white;
font-weight:bold;
}

nav ul li a:hover{
color:#f5c542;
}

/* HERO */

.hero{
display:flex;
align-items:center;
justify-content:space-between;
padding:60px;
flex-wrap:wrap;
}

.hero-text{
max-width:500px;
}

.hero-text h1{
font-size:55px;
}

.hero-text span{
color:#f5c542;
}

.btn{
display:inline-block;
background:#f5c542;
color:black;
padding:12px 25px;
margin-top:20px;
text-decoration:none;
border-radius:6px;
font-weight:bold;
}

.hero img{
width:350px;
border-radius:12px;
}

/* SERVICES */

.services{
padding:60px;
text-align:center;
}

.services h2{
font-size:40px;
margin-bottom:30px;
}

.service-box{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
}

.box{
background:#1b263b;
padding:25px;
border-radius:10px;
}

.box:hover{
transform:scale(1.05);
transition:0.3s;
}

/* PORTFOLIO */

.portfolio{
padding:60px;
text-align:center;
}

.portfolio h2{
font-size:40px;
margin-bottom:30px;
}

.gallery{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.gallery img{
width:100%;
border-radius:10px;
}

/* CONTACT */

.contact{
padding:60px;
text-align:center;
}

.contact h2{
font-size:40px;
margin-bottom:20px;
}

form{
max-width:500px;
margin:auto;
}

input, textarea{
width:100%;
padding:12px;
margin:10px 0;
border:none;
border-radius:5px;
}

button{
background:#f5c542;
border:none;
padding:12px 25px;
font-weight:bold;
cursor:pointer;
}

/* FOOTER */

footer{
background:#1b263b;
text-align:center;
padding:20px;
margin-top:40px;
}

/* WHATSAPP */

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
padding:15px 20px;
border-radius:50px;
text-decoration:none;
font-weight:bold;
}

/* MOBILE */

@media(max-width:768px){

.hero{
flex-direction:column;
text-align:center;
}

.hero img{
margin-top:30px;
}

}

</style>
</head>

<body>

<!-- NAVBAR -->

<nav>
<div class="logo">👑 KINGS DESIGNS</div>

<ul>
<li><a href="#">Home</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#portfolio">Portfolio</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

<!-- HERO -->

<section class="hero">

<div class="hero-text">

<h1>Graphic <span>Design</span> Services</h1>

<p>
Professional logo design, posters, business cards,
and social media graphics.
</p>

<a class="btn" href="#contact">Contact Us</a>

<p style="margin-top:20px;">
📞 0719505475 <br>
📧 kingsleynovawa@gmail.com
</p>

</div>

<img src="yourimage.jpg">

</section>

<!-- SERVICES -->

<section id="services" class="services">

<h2>Our Services</h2>

<div class="service-box">

<div class="box">Logo & Brand Identity</div>

<div class="box">Poster Design</div>

<div class="box">Business Cards</div>

<div class="box">Social Media Graphics</div>

<div class="box">Photo Editing</div>

<div class="box">Web Design</div>

</div>

</section>

<!-- PORTFOLIO -->

<section id="portfolio" class="portfolio">

<h2>Our Work</h2>

<div class="gallery">

<img src="design1.jpg">
<img src="design2.jpg">
<img src="design3.jpg">

</div>

</section>

<!-- CONTACT -->

<section id="contact" class="contact">

<h2>Contact Us</h2>

<form>

<input type="text" placeholder="Your Name" required>

<input type="email" placeholder="Your Email" required>

<textarea rows="5" placeholder="Your Message"></textarea>

<button type="submit">Send Message</button>

</form>

</section>

<footer>

<p>© 2026 Kings Designs | Graphic Design Services</p>

</footer>

<a class="whatsapp" href="https://wa.me/254719505475">
WhatsApp
</a>

</body>
</html>
