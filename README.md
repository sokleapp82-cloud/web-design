<!DOCTYPE html> html>
<h lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport"! content="width=device-width, initial-scale=1.0">
    <title>document-structure.html</title>
    <link rel="stylesheet" href="style.css">
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #040404;
            margin: 0;
            padding: 20px;
        }
        .form-container {
            max-width: 500px;
            margin: 0 auto;
            background-color: #cfc3c3;
            padding: 20px 30px;
            border-radius: 5px;
            box-shadow: 0 2px 10px rgb(240, 237, 237);
        }
        h2 {
            text-align: center;
            color: #d30000;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #131212;
        }
        input[type="text"],
        input[type="email"],
        select {
            width: 100%;
            padding: 10px;
            border: 1px solid #0b0909;
            border-radius: 4px;
            box-sizing: border-box;
        }
        .radio-group {
            display: flex;
            gap: 15px;
            margin-bottom: 15px;
        }
        .radio-group label {
            font-weight: normal;
            display: inline;
        }
        button {
            width: 100%;
            padding: 10px;
            border: none;
            color: #fff;
            font-size: 16px;
            border-radius: 4px;
            cursor: pointer;
        }
        button:hover {
            background-color: #d11121;
        }
    </style>
</head> 
<body>
    <div class="form-container">
        <h3>Contact Form</h3>
        <form action="#" method="post">
            <label for="FirstName">First Name:</label>
            <input type="text" id="FirstName" name="FirstName" required>
            <label for="Last Name">Last Name:</label>
            <input type="text" id="LastName" name="LastName" required>
            <label for="Nikname">Nickname:</label>
            <input type="text" id="name" name="name" required>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
            <label for="subjects">Subjects:</label>
            <input type="text" id="subjects" name="subjects" required>
            <label for="Validation">Validation:</label>
            <input type="text" id="Validation" name="Validation" required>

            <label for="gender">Gender:</label>
            <div class="radio-group">
                <label><input type="radio" name="gender" value="male" required> Male</label>
                <label><input type="radio" name="gender" value="female"> Female</label>
            </div>
            <button type="submit">Submit</button>
        </form>
    </div>
</body>
</html>
