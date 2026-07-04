// Allowed usernames
const allowedUsers = [
    "samiksha",
    "manasa",
    "deepthi",
    "lavanya",
    "amrutha",
    "nikitha"
];

function login() {

    const username = document
        .getElementById("username")
        .value
        .trim()
        .toLowerCase();

    const password = document
        .getElementById("password")
        .value;

    const error = document.getElementById("error");

    if (allowedUsers.includes(username) && password === "homies") {

        // Save user's name
        localStorage.setItem("username", username);

        // Redirect
        window.location.href = "jackpot.html";

    } else {

        error.innerHTML = "❌ Access Denied! Homies Only.";

        const box = document.querySelector(".login-box");

        box.animate([
            { transform: "translateX(-8px)" },
            { transform: "translateX(8px)" },
            { transform: "translateX(-8px)" },
            { transform: "translateX(8px)" },
            { transform: "translateX(0px)" }
        ], {
            duration: 400
        });

    }

}