# Licznik
liCZNIK
<!DOCTYPE html>
<html>
<head>
    <title>Licznik</title>
</head>
<body>

<h1 id="liczba">0</h1>
<button onclick="klik()">Kliknij</button>
<button onclick="reset()">Reset</button>
<button onclick="plus_pięć()">Plus_pięć</button>
<button onclick="minus_pięć()">Minus_pięć</button>
<button onclick="color()">Kolor</button>



<script>
let licznik = 0;

function klik() {
    licznik = licznik + 1;
    document.getElementById("liczba").innerText = licznik;
}
function reset() {
    licznik = 0;
    document.getElementById("liczba").innerText = licznik;
}
function plus_pięć() {
    licznik = licznik + 5;
    document.getElementById("liczba").innerText = licznik;

}
function minus_pięć() {
    licznik = licznik - 5;
    document.getElementById("liczba").innerText = licznik;
}
function color() {
    if (licznik > 67) {
        document.getElementById("liczba").style.color = "yellow";
    }
    else if (licznik < 67) {
        document.getElementById("liczba").style.color = "red";
    }
    else {
        document.getElementById("liczba").style.color = "green";
    }
}   



     



</script>

</body>
</html>
