<script lang="ts">
  import { invoke } from "@tauri-apps/api/core";

  let url = $state("");
  let response = $state("");

  async function handleSendRequest() {
    response = await invoke("send_request", { url });
  }
</script>

<main class="container">
  <input type="text" bind:value={url} />
  <button onclick={handleSendRequest}>Send</button>
  <p>{response}</p>
</main>
