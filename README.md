# Message-only-
Try to check server 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Contact Me | Yudan</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    min-height: 100vh;
    background: linear-gradient(135deg, #101827, #243b65);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    color: white;
}

.container {
    width: 100%;
    max-width: 480px;
    background: #ffffff;
    color: #222;
    padding: 35px 25px;
    border-radius: 20px;
    box-shadow: 0 15px 45px rgba(0,0,0,0.3);
}

.header {
    text-align: center;
    margin-bottom: 25px;
}

.header .icon {
    font-size: 48px;
}

.header h1 {
    margin: 12px 0;
    color: #172b4d;
}

.header p {
    color: #777;
    font-size: 14px;
    line-height: 1.6;
}

label {
    display: block;
    font-weight: bold;
    margin: 15px 0 7px;
    color: #333;
}

input, textarea {
    width: 100%;
    padding: 13px;
    border: 1px solid #ddd;
    border-radius: 9px;
    outline: none;
    font-size: 15px;
}

input:focus, textarea:focus {
    border-color: #356ae6;
    box-shadow: 0 0 5px #356ae655;
}

textarea {
    height: 130px;
    resize: vertical;
}

button {
    width: 100%;
    padding: 15px;
    margin-top: 22px;
    background: #2458d3;
    color: white;
    border: none;
    border-radius: 9px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #153da0;
    transform: translateY(-2px);
}

.email {
    text-align: center;
    margin-top: 20px;
    font-size: 13px;
    color: #777;
    overflow-wrap: anywhere;
}

.footer {
    text-align: center;
    color: #999;
    margin-top: 22px;
    font-size: 12px;
}
</style>
</head>

<body>

<div class="container">

    <div class="header">
        <div class="icon">✉️</div>
        <h1>Contact Me</h1>
        <p>
            Have a question, suggestion or idea?
            Send me a message using the form below.
        </p>
    </div>

    <form id="contactForm">

        <label for="name">Your Name</label>
        <input
            type="text"
            id="name"
            placeholder="Enter your name"
            required
        >

        <label for="email">Your Email</label>
        <input
            type="email"
            id="email"
            placeholder="Enter your email"
            required
        >

        <label for="subject">Subject</label>
        <input
            type="text"
            id="subject"
            placeholder="Enter message subject"
            required
        >

        <label for="message">Your Message</label>
        <textarea
            id="message"
            placeholder="Write your message here..."
            required
        ></textarea>

        <button type="submit">
            ✉ Send Message
        </button>

    </form>

    <div class="email">
        Messages addressed to:<br>
        <strong>ghimireyudan629@gmail.com</strong>
    </div>

    <div class="footer">
        © 2026 Yudan | All Rights Reserved
    </div>

</div>

<script>
document.getElementById("contactForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    const name = document.getElementById("name").value;
    const email = document.getElementById("email").value;
    const subject = document.getElementById("subject").value;
    const message = document.getElementById("message").value;

    const receiver = "ghimireyudan629@gmail.com";

    const body =
        "Name: " + name + "\n" +
        "Sender Email: " + email + "\n\n" +
        "Message:\n" + message;

    const mailto =
        "mailto:" + receiver +
        "?subject=" + encodeURIComponent(subject) +
        "&body=" + encodeURIComponent(body);

    window.location.href = mailto;

});
</script>

</body>
</html>
