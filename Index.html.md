#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>House of Muse</title>  
  
<style>  
/* RESET */  
* {  
    margin: 0;  
    padding: 0;  
    box-sizing: border-box;  
    font-family: 'Arial', sans-serif;  
}  
  
/* COLORS */  
:root {  
    --pink: #f8c8dc;  
    --dark-pink: #e89ab3;  
    --white: #ffffff;  
    --text: #333;  
}  
  
/* BODY */  
body {  
    background: var(--white);  
    color: var(--text);  
}  
  
/* NAVBAR */  
.navbar {  
    display: flex;  
    justify-content: space-between;  
    padding: 15px 30px;  
    background: var(--white);  
    border-bottom: 1px solid #eee;  
}  
  
.logo {  
    font-size: 20px;  
    font-weight: bold;  
}  
  
.nav-links a {  
    margin-left: 15px;  
    text-decoration: none;  
    color: var(--text);  
    font-size: 14px;  
}  
  
/* HERO */  
.hero {  
    height: 80vh;  
    background: var(--pink);  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    text-align: center;  
}  
  
.hero h1 {  
    font-size: 36px;  
    margin-bottom: 10px;  
}  
  
.hero p {  
    font-size: 16px;  
    margin-bottom: 20px;  
}  
  
.hero button {  
    padding: 10px 20px;  
    border: none;  
    background: var(--dark-pink);  
    color: white;  
    cursor: pointer;  
    border-radius: 5px;  
}  
  
/* SECTION */  
.section {  
    padding: 40px 20px;  
    text-align: center;  
}  
  
/* CATEGORIES */  
.categories {  
    display: flex;  
    justify-content: center;  
    gap: 15px;  
    flex-wrap: wrap;  
}  
  
.category {  
    padding: 15px 25px;  
    background: var(--pink);  
    border-radius: 20px;  
    cursor: pointer;  
    font-size: 14px;  
}  
  
/* PRODUCTS */  
.products {  
    display: grid;  
    grid-template-columns: repeat(4, 1fr);  
    gap: 20px;  
    padding: 20px;  
}  
  
.product {  
    border: 1px solid #eee;  
    padding: 15px;  
    border-radius: 10px;  
    text-align: left;  
}  
  
.product img {  
    width: 100%;  
    border-radius: 10px;  
}  
  
.product h3 {  
    margin: 10px 0;  
    font-size: 16px;  
}  
  
.product p {  
    font-size: 14px;  
    margin-bottom: 10px;  
}  
  
.product button {  
    width: 100%;  
    padding: 8px;  
    border: none;  
    background: var(--dark-pink);  
    color: white;  
    border-radius: 5px;  
    cursor: pointer;  
}  
  
/* FOOTER */  
.footer {  
    padding: 20px;  
    text-align: center;  
    background: var(--pink);  
    font-size: 14px;  
}  
  
/* RESPONSIVE */  
@media(max-width: 768px) {  
    .products {  
        grid-template-columns: repeat(2, 1fr);  
    }  
  
    .hero h1 {  
        font-size: 28px;  
    }  
}  
  
@media(max-width: 480px) {  
    .products {  
        grid-template-columns: 1fr;  
    }  
  
    .navbar {  
        flex-direction: column;  
        align-items: center;  
    }  
  
    .nav-links {  
        margin-top: 10px;  
    }  
}  
</style>  
</head>  
  
<body>  
  
<!-- NAVBAR -->  
<div class="navbar">  
    <div class="logo">House of Muse</div>  
    <div class="nav-links">  
        <a href="#">Home</a>  
        <a href="#">Shop</a>  
        <a href="#">Contact</a>  
    </div>  
</div>  
  
<!-- HERO -->  
<div class="hero">  
    <div>  
        <h1>Welcome Home</h1>  
        <p>Discover your style with House of Muse</p>  
        <button>Shop Now</button>  
    </div>  
</div>  
  
<!-- CATEGORIES -->  
<div class="section">  
    <h2>Categories</h2>  
    <div class="categories">  
        <div class="category">Clothing</div>  
        <div class="category">Accessories</div>  
        <div class="category">Footwear</div>  
        <div class="category">New Arrivals</div>  
    </div>  
</div>  
  
<!-- PRODUCTS -->  
<div class="section">  
    <h2>Our Products</h2>  
    <div class="products">  
  
        <div class="product">  
            <img src="https://via.placeholder.com/300" alt="">  
            <h3>Product 1</h3>  
            <p>₹999</p>  
            <button>Add to Cart</button>  
        </div>  
  
        <div class="product">  
            <img src="https://via.placeholder.com/300" alt="">  
            <h3>Product 2</h3>  
            <p>₹1299</p>  
            <button>Add to Cart</button>  
        </div>  
  
        <div class="product">  
            <img src="https://via.placeholder.com/300" alt="">  
            <h3>Product 3</h3>  
            <p>₹799</p>  
            <button>Add to Cart</button>  
        </div>  
  
        <div class="product">  
            <img src="https://via.placeholder.com/300" alt="">  
            <h3>Product 4</h3>  
            <p>₹1499</p>  
            <button>Add to Cart</button>  
        </div>  
  
    </div>  
</div>  
  
<!-- FOOTER -->  
<div class="footer">  
    © 2026 House of Muse. All rights reserved.  
</div>  
  
</body>  
</html>  
