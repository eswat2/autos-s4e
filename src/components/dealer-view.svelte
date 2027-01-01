<script>
  import DealerCard from './dealer-card.svelte';
  import VehicleList from './vehicle-list.svelte';
  import { state } from '../utils';
</script>

{#if !state.loading}
  <div class="flex flex-col">
    {#if state.dealer}
      <DealerCard dealer={state.dealer} />
      {#if state.dealer.vehicles}
        <VehicleList list={state.dealer.vehicles} />
      {/if}
    {/if}
  </div>
{/if}
