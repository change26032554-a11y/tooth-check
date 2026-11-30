* {
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: Arial, sans-serif;
}

html {
scroll-behavior: smooth;
}

body {
background: #f5faff;
color: #263d50;
line-height: 1.7;
}

header {
background: white;
padding: 18px 7%;
display: flex;
justify-content: space-between;
align-items: center;
flex-wrap: wrap;
gap: 15px;
}

header h2 {
color: #399bc3;
}

nav {
display: flex;
gap: 18px;
flex-wrap: wrap;
}

nav a {
text-decoration: none;
color: #263d50;
}

nav a:hover {
color: #399bc3;
}

section {
padding: 65px 8%;
text-align: center;
scroll-margin-top: 20px;
}

.hero {
min-height: 400px;
background: linear-gradient(120deg,#dff3fc,#ffffff);
display: flex;
align-items: center;
justify-content: space-around;
flex-wrap: wrap;
gap: 25px;
}

.hero h1 {
font-size: 45px;
color: #399bc3;
}

.hero p {
margin: 15px 0 25px;
}

.tooth {
font-size: 130px;
background: #d5effa;
border-radius: 50%;
padding: 30px;
}

.btn {
display: inline-block;
background: #399bc3;
color: white;
padding: 12px 25px;
border-radius: 25px;
text-decoration: none;
}

.cards {
display: grid;
grid-template-columns: repeat(auto-fit,minmax(150px,1fr));
gap: 20px;
margin-top: 30px;
}

.cards button {
background: white;
color: #399bc3;
border: none;
border-radius: 15px;
padding: 30px 10px;
font-size: 19px;
cursor: pointer;
box-shadow: 0 3px 12px #dceaf2;
}

.cards button:hover {
background: #e5f5fc;
transform: translateY(-3px);
}

#result {
display: none;
margin-top: 30px;
padding: 25px;
background: white;
border-radius: 15px;
text-align: left;
}

.info {
background: white;
padding: 20px;
margin: 15px auto;
border-radius: 15px;
max-width: 650px;
text-align: left;
}

.info h3 {
color: #399bc3;
}

#knowledge {
background: #eaf5fb;
}

footer {
background: #263d50;
color: white;
padding: 25px;
text-align: center;
}

@media(max-width:600px) {
header {
flex-direction: column;
}

nav {
justify-content: center;
gap: 12px;
}

.hero h1 {
font-size: 32px;
}

.tooth {
font-size: 85px;
}
}
