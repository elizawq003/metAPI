<script lang="ts">
    const { data, pdImage } = $props();
    //const {pdImage} = $props();
    //import pd from '$lib/assets/pd.png'; 

</script>

<div class="bg-red-500 h-32 text-white">
<h1 class="text-2xl font-bold ml-4">The Met Inventory Pages</h1>
<!--hyperlink to the each page-->
<div class="flex gap-8 items-center w-full mt-10 ml-4">
    <a href = "/">Home</a>
    <a href = "436535/">Wheat Field with Cypresses</a>
    <a href = "11417/">Washington Crossing the Delaware</a>
</div>
</div>

<div class="container mt-4 space-y-2 flex flex-col text-left max-w-3xl mx-auto">

<h2 class = "text-lg font-bold" >{data.title}</h2>
<p>Medium: {data.medium}</p>
<p>Dimensions: {data.dimensions}</p>
<p>Artist Name: {data.artistDisplayName}</p>
<p>Artist Bio: {data.artistDisplayBio}</p>
<p>Department: {data.department}</p>
<p>Repository: {data.repository}</p>
{#if data.isPublicDomain === true}
    <p class="flex items-center gap-2">Publica Domain:<img src = {pdImage} alt="Public Domain Icon"></p>
{:else}
    <p>Not Publica Domain</p>
{/if}
<a href = "{data.objectURL}">The Met URL: <span class="text-blue-600 hover:text-blue-800 hover:underline">{data.objectURL}</span></a>
{#if data.primaryImageSmall !== ""}
    <img src = {data.primaryImageSmall} alt = "{data.title} image" class = "w-1/2 h-1/2">

{:else}
     <p class="text-red-500">image is not avaliable </p>
{/if}

</div>
