<!-- script -->
<script>
    import Navbar from "#lib/components/layouts/Navbar.svelte";
    import Card from "#lib/components/ui/Card.svelte";

    let value = $state(0);
    function tambahCounter(){
        value += 1;
    }

    function kurangCounter() {
         value -= 1;
    }
</script>

<!-- html -->
<Navbar />
<Card Name="angga" Age="18"/>
<h1>Learning Svelte Fundamental</h1>

<p>nilai : {value}</p>
<button on:click={tambahCounter}>counter +1</button>
<button on:click={kurangCounter} disabled={value == 0}>counter -1</button><br>

<!-- link -->
<a data-sveltekit-preload-data="tap" href="/contact">Contact</a> <br>
<a data-sveltekit-preload-data="tap" href="admin">Admin</a>

<!-- style -->