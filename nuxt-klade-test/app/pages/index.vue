<script setup>
const config = useRuntimeConfig()
const appName = config.public.appName || '(not set)'
const apiUrl = config.public.apiUrl || 'https://jsonplaceholder.typicode.com/todos/1'
const appNameSet = Boolean(config.public.appName)
const { data, error } = await useFetch(apiUrl)
</script>

<template>
  <main class="klade-probe">
    <h1>Klade Nuxt probe</h1>
    <p class="sub">
      Set <code>NUXT_PUBLIC_APP_NAME</code> and <code>NUXT_PUBLIC_API_URL</code> in Klade.
      They map to <code>runtimeConfig.public</code> and are inlined at <code>nuxt build</code>.
    </p>
    <section class="card">
      <div class="row">
        <span class="k">Status</span>
        <span :class="appNameSet ? 'ok' : 'bad'">
          {{ appNameSet ? 'NUXT_PUBLIC_APP_NAME injected' : 'NUXT_PUBLIC_APP_NAME missing' }}
        </span>
      </div>
      <div class="row"><span class="k">NUXT_PUBLIC_APP_NAME</span><span class="v">{{ appName }}</span></div>
      <div class="row"><span class="k">NUXT_PUBLIC_API_URL</span><span class="v">{{ apiUrl }}</span></div>
    </section>
    <section class="card">
      <div class="row"><span class="k">Fetched JSON</span><span class="k">GET {{ apiUrl }}</span></div>
      <pre>{{ JSON.stringify(error ? { error: error.message } : data, null, 2) }}</pre>
    </section>
  </main>
</template>

<style scoped>
.klade-probe {
  max-width: 44rem;
  margin: 0 auto;
  padding: 2.5rem 1.25rem;
  min-height: 100vh;
  background: #0b1220;
  color: #e8eef7;
}
h1 { margin: 0 0 .4rem; font-size: 1.6rem; }
.sub { color: #9fb0c8; margin-bottom: 1.5rem; }
.card {
  background: #121b2c;
  border: 1px solid #24324a;
  border-radius: 12px;
  padding: 1.1rem 1.2rem;
  margin-bottom: 1rem;
}
.row {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  padding: .45rem 0;
  border-bottom: 1px solid #1e2a40;
}
.row:last-child { border-bottom: 0; }
.k { color: #9fb0c8; }
.v { font-family: ui-monospace, monospace; word-break: break-all; }
.ok { color: #4ade80; font-family: ui-monospace, monospace; }
.bad { color: #f87171; font-family: ui-monospace, monospace; }
pre { margin: 0; white-space: pre-wrap; word-break: break-word; font-size: .85rem; }
</style>
