<script lang="ts">
    const { data } = $props();
    import pd from '$lib/assets/pd.png'; 
    import ArtworkDetail from '$lib/components/artwork-detail.svelte';

</script>

<ArtworkDetail {data} pdImage = {pd}/>


