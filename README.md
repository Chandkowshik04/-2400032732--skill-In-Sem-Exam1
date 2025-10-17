# -2400032732--skill-In-Sem-Exam1
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KL University Store - Product Detail Pop-up</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f5f6fa;
      text-align: center;
      margin: 0;
      padding: 20px;
    }

    h1 {
      color: #2c3e50;
    }

    .product-list {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 20px;
      margin-top: 20px;
    }

    .product-card {
      background: #ffffff;
      padding: 15px;
      border-radius: 12px;
      width: 220px;
      cursor: pointer;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .product-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
    }

    /* Popup overlay */
    .popup-overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.6);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 999;
    }

    .popup {
      background: #fff;
      padding: 25px;
      border-radius: 12px;
      width: 400px;
      position: relative;
      text-align: center;
      animation: fadeIn 0.3s ease-in-out;
    }

    .popup img {
      width: 100%;
      border-radius: 10px;
    }

    .popup h2 {
      margin-top: 15px;
      color: #2c3e50;
    }

    .popup .price {
      font-weight: bold;
      color: #27ae60;
      margin-bottom: 10px;
    }

    .close-btn {
      position: absolute;
      top: 8px;
      right: 12px;
      background: #e74c3c;
      color: white;
      border: none;
      font-size: 20px;
      cursor: pointer;
      border-radius: 50%;
      width: 30px;
      height: 30px;
    }

    .close-btn:hover {
      background: #c0392b;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: scale(0.95);
      }
      to {
        opacity: 1;
        transform: scale(1);
      }
    }
  </style>
</head>
<body>

  <h1>KL University Store</h1>

  <div class="product-list">
    <div class="product-card" onclick="showPopup(0)">
      <h3>Wireless Headphones</h3>
      <p>₹1999</p>
      <p>Bluetooth, 10-hour battery life</p>
    </div>

    <div class="product-card" onclick="showPopup(1)">
      <h3>Smart Watch</h3>
      <p>₹2999</p>
      <p>Fitness tracking, Heart rate monitor</p>
    </div>

    <div class="product-card" onclick="showPopup(2)">
      <h3>Laptop Backpack</h3>
      <p>₹1499</p>
      <p>Water-resistant, 15-inch laptop fit</p>
    </div>
  </div>

  <!-- Popup -->
  <div class="popup-overlay" id="popupOverlay">
    <div class="popup" id="popup">
      <button class="close-btn" onclick="closePopup()">&times;</button>
      <img id="popupImage" src="" alt="">
      <h2 id="popupName"></h2>
      <p class="price" id="popupPrice"></p>
      <p id="popupDesc"></p>
    </div>
  </div>

  <script>
    const products = [
      {
        name: "Wireless Headphones",
        price: "₹1999",
        image: "https://images.unsplash.com/photo-1585386959984-a4155223168e?w=500",
        desc: "Experience immersive sound with our wireless headphones featuring noise cancellation and 10-hour battery backup. Perfect for study sessions and travel."
      },
      {
        name: "Smart Watch",
        price: "₹2999",
        image: "https://images.unsplash.com/photo-1519744792095-2f2205e87b6f?w=500",
        desc: "Stay connected and track your fitness goals with this stylish smartwatch. Includes a heart rate monitor, step counter, and notification alerts."
      },
      {
        name: "Laptop Backpack",
        price: "₹1499",
        image: "https://images.unsplash.com/photo-1600180758890-6a63b6d7d4bb?w=500",
        desc: "A durable, water-resistant backpack designed to protect your laptop and essentials. Ideal for students and professionals on the go."
      }
    ];

    function showPopup(index) {
      const product = products[index];
      document.getElementById("popupImage").src = product.image;
      document.getElementById("popupName").textContent = product.name;
      document.getElementById("popupPrice").textContent = product.price;
      document.getElementById("popupDesc").textContent = product.desc;
      document.getElementById("popupOverlay").style.display = "flex";
    }

    function closePopup() {
      document.getElementById("popupOverlay").style.display = "none";
    }
  </script>

</body>
</html>
