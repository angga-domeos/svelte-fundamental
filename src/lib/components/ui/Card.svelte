<script>
    let {Name, Age} = $props();
</script>


<div>
    <p>ini kartu dari components dibuat oleh {Name}</p>
    <p>Umur {Name} adalah {Age} tahun</p>

    <!-- 
    conditional pada HTML
    keyword untuk if pembukan menggunakan #if
    keyword untuk else menggunakan :else
    keyword untuk penutup if menggunakan /id
    dan semua di bungkus pada kurung kurawal kecuali inforasinya
    -->
    
    {#if Age<=12}
        <p>Anda masih anak-anak</p>
    {:else if Age>=12 && Age<=17}
        <p>Anda sudah remaja</p>
    {:else}
        <p>Anda sudah dewasa</p>
    {/if}
</div>



