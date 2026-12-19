<script>
  import VehicleCard from './vehicle-card.svelte';

  let { list = [] } = $props();
</script>

{#if list && list.length > 0}
  <div class="flex flex-col">
    {#each list as item}
      <VehicleCard value={item} />
    {/each}
  </div>
{/if}
