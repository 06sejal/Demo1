<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Restaurant Menu</title>
    <style>
        body {
            font-family: sans-serif;
            margin: 20px;
            background-color: #f4f4f4;
        }
        .menu-category {
            margin-bottom: 30px;
            background-color: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        .menu-category h2 {
            color: #333;
            border-bottom: 2px solid #eee;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        .menu-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
        }
        .item-name {
            font-weight: bold;
            color: #555;
        }
        .item-price {
            color: #777;
        }
        .item-description {
            font-size: 0.9em;
            color: #888;
            margin-top: 5px;
        }
    </style>
</head>
<body>

    <h1>Our Delicious Menu</h1>

    <div class="menu-category">
        <h2>Appetizers</h2>
        <div class="menu-item">
            <span class="item-name">Garlic Bread</span>
            <span class="item-price">$5.99</span>
        </div>
        <p class="item-description">Toasted bread with fresh garlic and herbs.</p>
        <div class="menu-item">
            <span class="item-name">Mozzarella Sticks</span>
            <span class="item-price">$7.50</span>
        </div>
        <p class="item-description">Golden-fried mozzarella with marinara sauce.</p>
    </div>

    <div class="menu-category">
        <h2>Main Courses</h2>
        <div class="menu-item">
            <span class="item-name">Spaghetti Bolognese</span>
            <span class="item-price">$14.99</span>
        </div>
        <p class="item-description">Classic pasta with rich meat sauce.</p>
        <div class="menu-item">
            <span class="item-name">Grilled Salmon</span>
            <span class="item-price">$18.75</span>
        </div>
        <p class="item-description">Served with roasted vegetables and lemon butter sauce.</p>
    </div>

    <div class="menu-category">
        <h2>Desserts</h2>
        <div class="menu-item">
            <span class="item-name">Chocolate Lava Cake</span>
            <span class="item-price">$8.00</span>
        </div>
        <p class="item-description">Warm chocolate cake with a molten center.</p>
        <div class="menu-item">
            <span class="item-name">New York Cheesecake</span>
            <span class="item-price">$7.25</span>
        </div>
        <p class="item-description">Creamy cheesecake with a berry compote.</p>
    </div>

</body>
</html>
