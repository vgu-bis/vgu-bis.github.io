

const ACCESS_CODE = "6789BIS";
const SESSION_KEY = "bis_portal_access";
const SESSION_VALUE = "v1";

const isLoginPage = window.location.pathname.endsWith("/login.html");

if (isLoginPage) {

    if (sessionStorage.getItem(SESSION_KEY) === SESSION_VALUE) {
        window.location.replace("index.html");
    }

    document.getElementById("loginForm").addEventListener("submit", function(event) {

        event.preventDefault();

        const enteredCode = document.getElementById("accessCode").value.trim();
        const errorMessage = document.getElementById("errorMessage");

        if (enteredCode === ACCESS_CODE) {

            sessionStorage.setItem(SESSION_KEY, SESSION_VALUE);

            window.location.replace("index.html");

        } else {

            errorMessage.textContent =
                "Incorrect access code. Please try again.";

        }

    });

} else {

    if (sessionStorage.getItem(SESSION_KEY) !== SESSION_VALUE) {
        window.location.replace("login.html");
    }

}

function logout() {

    sessionStorage.removeItem(SESSION_KEY);

    window.location.replace("login.html");

}
