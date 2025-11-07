# mobby
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Key Slim Drops - Drop Fat Fast</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f8f9fa;
            color: #333;
        }
        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 40px 20px;
            text-align: center;
        }
        h1 {
            color: #2d6a4f;
            font-size: 2rem;
            margin-bottom: 20px;
        }
        p {
            font-size: 1.1rem;
            margin-bottom: 30px;
        }
        input[type="email"] {
            padding: 15px;
            width: 80%;
            max-width: 400px;
            margin-bottom: 20px;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 1rem;
        }
        button {
            padding: 15px 30px;
            font-size: 1.1rem;
            color: #fff;
            background-color: #2d6a4f;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background-color: #1b4332;
        }
        .footer {
            margin-top: 50px;
            font-size: 0.85rem;
            color: #777;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Drop Fat Fast With This Natural Slimming Formula</h1>
        <p>Discover the revolutionary Key Slim Drops – a one-of-a-kind weight loss solution that’s taking the world by storm. Enter your email below to get instant access!</p>
        
        <form id="emailForm">
            <input type="email" id="email" placeholder="Enter your email" required>
            <br>
            <button type="submit">Get Key Slim Drops</button>
        </form>

        <div class="footer">
            &copy; 2025 Key Slim Drops. All rights reserved.
        </div>
    </div>

    <script>
        document.getElementById('emailForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const email = document.getElementById('email').value;
            
            if(email) {
                // For now, store email in localStorage (placeholder for real email service)
                localStorage.setItem('subscriberEmail', email);
                
                // Redirect to your affiliate link
                window.location.href = "https://getkeyslimdrops.cc/vsl1/#aff=SureshBhayo/";
            } else {
                alert("Please enter a valid email address.");
            }
        });
    </script>
</body>
</html>
