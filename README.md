<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Vault Supply — Independent Store</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background: #f5f5f5;
  color: #111;
}

.demo-banner {
  background: #f4c542;
  color: #111;
  text-align: center;
  padding: 9px;
  font-size: 12px;
  font-weight: bold;
}

header {
  background: #111;
  color: white;
  position: sticky;
  top: 0;
  z-index: 50;
}

nav {
  max-width: 1200px;
  margin: auto;
  padding: 18px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 25px;
  font-weight: 900;
}

.cart-btn {
  border: none;
  padding: 11px 16px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}

.hero {
  min-height: 430px;
  color: white;
  display: flex;
  align-items: center;
  background:
    linear-gradient(90deg, #111 0%, rgba(17,17,17,.75) 45%, rgba(17,17,17,.2)),
    linear-gradient(135deg, #333, #888);
}

.hero-content {
  max-width: 1200px;
  width: 100%;
  margin: auto;
  padding: 60px 20px;
}

.hero h1 {
  font-size: clamp(45px, 8vw, 82px);
  line-height: .95;
  margin-bottom: 20px;
}

.hero p {
  max-width: 520px;
  color: #ddd;
  font-size: 18px;
  line-height: 1.5;
  margin-bottom: 25px;
}

.shop-btn {
  background: white;
  border: none;
  padding: 14px 24px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}

main {
  max-width: 1200px;
  margin: auto;
  padding: 50px 20px;
}

.section-title {
  font-size: 32px;
  margin-bottom: 25px;
}

.filters {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 30px;
}

.filter {
  background: white;
  border: 1px solid #ccc;
  padding: 10px 17px;
  border-radius: 999px;
  cursor: pointer;
}

.filter.active,
.filter:hover {
  background: #111;
  color: white;
}

.products {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

.product {
  background: white;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 3px 15px rgba(0,0,0,.07);
}

.product-image {
  height: 240px;
  background: linear-gradient(135deg, #e7e7e7, #cfcfcf);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 70px;
}

.product-info {
  padding: 18px;
}

.category {
  color: #777;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 7px;
}

.product h3 {
  margin-bottom: 8px;
  font-size: 17px;
}

.price {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 14px;
}

.add-btn {
  width: 100%;
  border: none;
  background: #111;
  color: white;
  padding: 12px;
  border-radius: 7px;
  cursor: pointer;
  font-weight: bold;
}

footer {
  background: #111;
  color: white;
  text-align: center;
  padding: 40px 20px;
}

footer p {
  color: #aaa;
  margin-top: 8px;
  font-size: 13px;
}

/* CART */

.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.55);
  display: none;
  z-index: 80;
}

.overlay.show {
  display: block;
}

.cart {
  position: fixed;
  right: -450px;
  top: 0;
  width: min(450px, 100%);
  height: 100%;
  background: white;
  z-index: 90;
  transition: right .3s ease;
  display: flex;
  flex-direction: column;
}

.cart.open {
  right: 0;
}

.cart-header {
  padding: 20px;
  border-bottom: 1px solid #ddd;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.close-cart {
  background: none;
  border: none;
  font-size: 28px;
  cursor: pointer;
}

.cart-items {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
}

.cart-item {
  display: flex;
  gap: 12px;
  padding: 15px 0;
  border-bottom: 1px solid #eee;
}

.cart-item-image {
  width: 65px;
  height: 65px;
  border-radius: 8px;
  background: #eee;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 28px;
}

.cart-item-info {
  flex: 1;
}

.quantity {
  display: flex;
  align-items: center;
  gap: 9px;
  margin-top: 8px;
}

.quantity button {
  width: 26px;
  height: 26px;
  border: 1px solid #ccc;
  background: white;
  border-radius: 4px;
  cursor: pointer;
}

.remove {
  border: none;
  background: none;
  color: #c00;
  cursor: pointer;
  font-size: 12px;
  margin-top: 5px;
}

.cart-footer {
  border-top: 1px solid #ddd;
  padding: 20px;
}

.total {
  display: flex;
  justify-content: space-between;
  font-size: 21px;
  font-weight: bold;
  margin-bottom: 15px;
}

.checkout {
  width: 100%;
  border: none;
  background: #111;
  color: white;
  padding: 15px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}

.empty {
  text-align: center;
  color: #777;
  padding: 50px 10px;
}

/* CHECKOUT MODAL */

.checkout-modal {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.65);
  display: none;
  align-items: center;
  justify-content: center;
  z-index: 150;
  padding: 20px;
}

.checkout-modal.show {
  display: flex;
}

.checkout-box {
  width: min(460px, 100%);
  background: white;
  border-radius: 16px;
  padding: 25px;
}

.checkout-box h2 {
  margin-bottom: 8px;
}

.checkout-note {
  color: #666;
  font-size: 14px;
  line-height: 1.5;
  margin-bottom: 20px;
}

.cashapp {
  background: #e8f8e8;
  border: 1px solid #b8dfb8;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 18px;
  text-align: center;
}

.cashapp-label {
  font-size: 13px;
  color: #555;
  margin-bottom: 5px;
}

.cashapp-handle {
  font-size: 26px;
  font-weight: 900;
}

.order-total {
  display: flex;
  justify-content: space-between;
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 20px;
}

.confirm-btn {
  width: 100%;
  border: none;
  background: #111;
  color: white;
  padding: 14px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  margin-bottom: 10px;
}

.cancel-btn {
  width: 100%;
  border: 1px solid #ccc;
  background: white;
  padding: 13px;
  border-radius: 8px;
  cursor: pointer;
}

.disclaimer {
  font-size: 11px;
  color: #777;
  line-height: 1.5;
  margin-top: 15px;
}

@media (max-width: 900px) {
  .products {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 550px) {
  .products {
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
  }

  .product-image {
    height: 170px;
    font-size: 55px;
  }

  .product-info {
    padding: 13px;
  }

  .product h3 {
    font-size: 14px;
  }
}
</style>
</head>

<body>

<div class="demo-banner">
  INDEPENDENT STORE — NOT AFFILIATED WITH NIKE, JORDAN, BEATS, OR OTHER BRANDS
</div>

<header>
  <nav>
    <div class="logo">VAULT SUPPLY</div>

    <button class="cart-btn" onclick="openCart()">
      🛒 Cart (<span id="cartCount">0</span>)
    </button>
  </nav>
</header>

<section class="hero">
  <div class="hero-content">
    <h1>FRESH PAIRS.<br>FRESH FITS.</h1>

    <p>
      Sneakers, streetwear, fragrance and audio gear
      from an independent fictional storefront.
    </p>

    <button class="shop-btn" onclick="scrollToShop()">
      Shop Collection
    </button>
  </div>
</section>

<main id="shop">

  <h2 class="section-title">Shop Collection</h2>

  <div class="filters">
    <button class="filter active" data-category="all">All</button>
    <button class="filter" data-category="sneakers">Sneakers</button>
    <button class="filter" data-category="clothing">Clothing</button>
    <button class="filter" data-category="fragrance">Cologne</button>
    <button class="filter" data-category="audio">Audio</button>
  </div>

  <div class="products" id="products"></div>

</main>

<footer>
  <strong>VAULT SUPPLY</strong>

  <p>
    Independent storefront. Product names and descriptions are fictional.
  </p>
</footer>


<!-- CART -->

<div class="overlay" id="overlay" onclick="closeCart()"></div>

<aside class="cart" id="cart">

  <div class="cart-header">
    <h2>Your Cart</h2>

    <button class="close-cart" onclick="closeCart()">
      ×
    </button>
  </div>

  <div class="cart-items" id="cartItems"></div>

  <div class="cart-footer">

    <div class="total">
      <span>Total</span>
      <span>$<span id="cartTotal">0.00</span></span>
    </div>

    <button class="checkout" onclick="openCheckout()">
      Continue to Checkout
    </button>

  </div>

</aside>


<!-- CHECKOUT -->

<div class="checkout-modal" id="checkoutModal">

  <div class="checkout-box">

    <h2>Cash App Checkout</h2>

    <p class="checkout-note">
      Review your total and use the Cash App handle below
      to make your payment.
    </p>

    <div class="cashapp">

      <div class="cashapp-label">
        Cash App payment handle
      </div>

      <div class="cashapp-handle">
        $yoshiking12
      </div>

    </div>

    <div class="order-total">
      <span>Order Total</span>
      <span>$<span id="checkoutTotal">0.00</span></span>
    </div>

    <button class="confirm-btn" onclick="paymentInstructions()">
      I've Paid — Submit Order
    </button>

    <button class="cancel-btn" onclick="closeCheckout()">
      Cancel
    </button>

    <p class="disclaimer">
      Only send payment to the displayed Cash App handle.
      Never provide your Cash App password, PIN, verification code,
      or login information to this website.
    </p>

  </div>

</div>


<script>

const products = [

  {
    id: 1,
    name: "Retro 4 High — Midnight",
    category: "sneakers",
    price: 189,
    icon: "👟"
  },

  {
    id: 2,
    name: "Retro 4 High — Ice",
    category: "sneakers",
    price: 179,
    icon: "👟"
  },

  {
    id: 3,
    name: "Street Tech Set — Black",
    category: "clothing",
    price: 95,
    icon: "🧥"
  },

  {
    id: 4,
    name: "Street Tech Set — Grey",
    category: "clothing",
    price: 90,
    icon: "👕"
  },

  {
    id: 5,
    name: "Noir Mist Cologne",
    category: "fragrance",
    price: 65,
    icon: "🧴"
  },

  {
    id: 6,
    name: "Midnight Oud",
    category: "fragrance",
    price: 78,
    icon: "🧴"
  },

  {
    id: 7,
    name: "Studio Wireless Headphones",
    category: "audio",
    price: 149,
    icon: "🎧"
  },

  {
    id: 8,
    name: "Vault Wireless Buds",
    category: "audio",
    price: 89,
    icon: "🎧"
  }

];


let cart = [];


function renderProducts(category = "all") {

  const container = document.getElementById("products");

  const filtered =
    category === "all"
      ? products
      : products.filter(
          product => product.category === category
        );

  container.innerHTML = filtered.map(product => `

    <div class="product">

      <div class="product-image">
        ${product.icon}
      </div>

      <div class="product-info">

        <div class="category">
          ${product.category}
        </div>

        <h3>
          ${product.name}
        </h3>

        <div class="price">
          $${product.price.toFixed(2)}
        </div>

        <button
          class="add-btn"
          onclick="addToCart(${product.id})">
          Add to Cart
        </button>

      </div>

    </div>

  `).join("");
}


function addToCart(id) {

  const product = products.find(
    product => product.id === id
  );

  const existing = cart.find(
    item => item.id === id
  );

  if (existing) {
    existing.quantity++;
  } else {
    cart.push({
      ...product,
      quantity: 1
    });
  }

  updateCart();
  openCart();
}


function changeQuantity(id, amount) {

  const item = cart.find(
    product => product.id === id
  );

  if (!item) return;

  item.quantity += amount;

  if (item.quantity <= 0) {
    cart = cart.filter(
      product => product.id !== id
    );
  }

  updateCart();
}


function removeFromCart(id) {

  cart = cart.filter(
    product => product.id !== id
  );

  updateCart();
}


function updateCart() {

  const items = document.getElementById("cartItems");

  let count = 0;
  let total = 0;

  cart.forEach(item => {
    count += item.quantity;
    total += item.price * item.quantity;
  });

  document.getElementById("cartCount").textContent = count;

  document.getElementById("cartTotal").textContent =
    total.toFixed(2);

  document.getElementById("checkoutTotal").textContent =
    total.toFixed(2);


  if (cart.length === 0) {

    items.innerHTML = `
      <div class="empty">
        Your cart is empty.
      </div>
    `;

    return;
  }


  items.innerHTML = cart.map(item => `

    <div class="cart-item">

      <div class="cart-item-image">
        ${item.icon}
      </div>

      <div class="cart-item-info">

        <h4>${item.name}</h4>

        <div>
          $${item.price.toFixed(2)}
        </div>

        <div class="quantity">

          <button onclick="changeQuantity(${item.id}, -1)">
            −
          </button>

          <span>${item.quantity}</span>

          <button onclick="changeQuantity(${item.id}, 1)">
            +
          </button>

        </div>

        <button
          class="remove"
          onclick="removeFromCart(${item.id})">
          Remove
        </button>

      </div>

    </div>

  `).join("");
}


function openCart() {

  document.getElementById("cart")
    .classList.add("open");

  document.getElementById("overlay")
    .classList.add("show");
}


function closeCart() {

  document.getElementById("cart")
    .classList.remove("open");

  document.getElementById("overlay")
    .classList.remove("show");
}


function openCheckout() {

  if (cart.length === 0) {
    alert("Your cart is empty.");
    return;
  }

  closeCart();

  document.getElementById("checkoutModal")
    .classList.add("show");
}


function closeCheckout() {

  document.getElementById("checkoutModal")
    .classList.remove("show");
}


function paymentInstructions() {

  alert(
    "Order submitted for review.\n\n" +
    "Payment handle: $yoshiking12\n\n" +
    "A real store should verify the payment " +
    "before fulfilling the order."
  );

  closeCheckout();
}


function scrollToShop() {

  document.getElementById("shop")
    .scrollIntoView({
      behavior: "smooth"
    });
}


document.querySelectorAll(".filter")
.forEach(button => {

  button.addEventListener("click", () => {

    document.querySelectorAll(".filter")
      .forEach(btn =>
        btn.classList.remove("active")
      );

    button.classList.add("active");

    renderProducts(
      button.dataset.category
    );

  });

});


renderProducts();
updateCart();

</script>

</body>
</html>
