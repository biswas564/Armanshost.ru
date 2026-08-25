<!doctype html>


<style>
.redirect-box {
  text-align: center;
  padding: 50px 20px;
  font-family: Arial, sans-serif;
}

.redirect-box h2 {
  margin-bottom: 10px;
}

.redirect-box p {
  color: #666;
}

.loader {
  width: 45px;
  height: 45px;
  border: 5px solid #ddd;
  border-top: 5px solid #333;
  border-radius: 50%;
  margin: 25px auto;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  100% {
    transform: rotate(360deg);
  }
}

#countdown {
  font-weight: bold;
  font-size: 22px;
}
</style>




<div class="redirect-box">
  <h2>Redirecting...</h2>
  <p>Please wait <span id="countdown">3</span> seconds</p>

  <div class="loader"></div>
</div>

<script>
let seconds = 3;

const countdown = document.getElementById("countdown");

const timer = setInterval(function() {
  seconds--;
  countdown.textContent = seconds;

  if (seconds <= 0) {
    clearInterval(timer);

    window.location.href = "https://omg10.com/4/11632088";
  }
}, 1000);
</script>


</!doctype># Armanshost.ru
Arman Biswas link
