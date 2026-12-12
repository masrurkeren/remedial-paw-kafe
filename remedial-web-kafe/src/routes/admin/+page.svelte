<script lang="ts">
  import { goto } from "$app/navigation";

  $effect(() => {
    goto("/admin/menu");
  });
</script>

<p class="info-redirect">Membuka manajemen menu...</p>

<style>
  .info-redirect {
    color: #4f715d;
    font-weight: 600;
  }
</style>