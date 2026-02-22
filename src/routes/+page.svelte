<script lang="ts">
    import type { MetMuseumHolding } from "$lib/index";
    import bg from '$lib/assets/bg.jpeg'; 
    import { Button } from "$lib/components/ui/button/index.js"; 
    import { Input } from "$lib/components/ui/input/index.js";

    let searchTerm = $state<string>('');
    let searchStatus = $state<boolean>(false);
    let results = $state([]); 
    

    // async function search(): Iterate over the results and display the ObjectID on the page
    async function search(){
        if (!searchTerm) return;

        searchStatus = true;
        results = [];
        const url = `https://collectionapi.metmuseum.org/public/collection/v1/search?q=${searchTerm}`;

        try{
            const response = await fetch(url);
            const data = await response.json();
            if(data.objectIDs && data.objectIDs.length > 0){
                //only take the first 10 responses
                results = data.objectIDs?.slice(0, 10);
            }else{
                
                results =[];
            }
        }catch (error) {
            console.error('Search failed:', error);
            results = [];
            searchStatus = false;
        }
    }

    //async function getObjectData(id: number) 
    async function getObjectData(id: number) {
        const url = `https://collectionapi.metmuseum.org/public/collection/v1/objects/${id}`;

        try{
            const response = await fetch(url);
            if (!response.ok){
                throw new Error('Response failed!'); 
            }
            const data = await response.json();

            const objectData: MetMuseumHolding = {
                objectID: data.objectID,
                title: data.title,
                medium: data.medium,
                dimensions: data.dimensions,
                artistDisplayName: data.artistDisplayName,
                artistDisplayBio: data.artistDisplayBio,
                department: data.department,
                repository: data.repository,
                isPublicDomain: data.isPublicDomain,
                primaryImageSmall: data.primaryImageSmall,
                objectURL: data.objectURL
            }

            return objectData;
        }catch(error){
            console.error(`fetch object:${id} failed`, error);
            return;
        }
    }
        
    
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


<!--img here-->
<div class = "flex justify-center w-full"><img src = {bg} alt="the MET"class="w-200 h-50"></div>

<div class="mb-10 flex flex-col text-left mt-10 max-w-3xl mx-auto">
<!--hyperlink to the objects-->
<p class = "text-lg font-bold mb-2 ">Welcome to the Met Inventory Info Website</p>
<p class = "text-sm mt-0 mb-6">This Website displays information on two artworks at the Metropolitian Museum of Art:</p>

<div class = "flex flex-col mb-6 gap-1">
<a href = "436535/" class="no-underline hover:text-gray-400 hover:underline">1. Wheat Field with Cypresses by Vincent van Gogh</a>
<a href = "11417/" class="no-underline hover:text-gray-400 hover:underline">2. Washington Crossing the Delaware by Emanuel Leutze</a>
</div>

<p class = "text-sm mb-4">You can also learn about the artist, medium, dimension, and location of the artworks, 
    and check out out more informtaion about them on the official Met website. Enjoy the exploration!
</p>

<!--input and search button-->
<div class="flex flex-col  gap-4 mb-8 mt-1">
<Input type="text" bind:value={searchTerm} class="w-2/3 sm:w-96 rounded-sm border-2" placeholder="Search for artworks by keyword(limit 10)..."/>
<Button onclick={search} class="bg-blue-600 text-white w-1/8 px-4 py-1.5 font-medium rounded-md active:scale-95 hover:bg-blue-700 ">Search</Button>
</div>

<!-- Output block -->
<!--search results limit to 10-->

<div class="flex flex-col gap-2">


{#each results as id}

    {#await getObjectData(id) }
        <p> loading...</p>

    {:then objectData}
        <a href="{objectData.objectID}/" class="text-blue-600 hover:text-blue-800 hover:underline"> 
            {objectData.title}</a>
       

    {:catch error}
        <p class="text-red-500">Error fetching results</p>
    {/await}
{:else}
    <p class = "text-gray-500">No results found. Try searching for "sunflower" or "monet".</p>
{/each}
</div>

</div>





