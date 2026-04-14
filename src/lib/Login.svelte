<script lang="ts">
  let { currentView = $bindable<string>() } = $props();

  let username = $state('');
  let password = $state('');
  let loading = $state(false);
  let message = $state({ text: '', type: '' });

  async function handleLogin(event: Event) {
    event.preventDefault();

    loading = true;
    message = {
      text: '',
      type: '',
    };

    try {
      const response = await fetch('/api/v1/users/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ username, password }),
      });

      const text = await response.text();
      const data = text ? JSON.parse(text) : {};

      if (response.ok) {
        localStorage.setItem('token', data.token);

        message = { text: '✅ Login successful!', type: 'success' };

        username = '';
        password = '';
      } else {
        message = {
          text: data.message || '❌ Invalid username or password.',
          type: 'error',
        };
      }
    } catch (err) {
      message = { text: '❌ Connection to server failed.', type: 'error' };
    } finally {
      loading = false;
    }
  }
</script>

<div
  class="min-h-screen flex items-center justify-center bg-linear-to-br from-slate-50 to-slate-200 p-4"
>
  <div
    class="w-full max-w-md bg-white rounded-2xl shadow-xl overflow-hidden border border-slate-100"
  >
    <div class="bg-orange-600 p-8 text-center">
      <h2 class="text-3xl font-extrabold text-white tracking-tight">
        Welcome Back
      </h2>
      <p class="text-orange-100 mt-2">Sign in to manage your account</p>
    </div>

    <form onsubmit={handleLogin} class="p-8 space-y-5">
      <div>
        <label
          class="block text-sm font-semibold text-slate-700 mb-1"
          for="username"
        >
          Username
        </label>
        <input
          bind:value={username}
          type="text"
          id="username"
          required
          placeholder="admin"
          class="w-full px-4 py-2 rounded-lg border border-slate-200 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-hidden transition-all placeholder:text-slate-400"
        />
      </div>

      <div>
        <label
          class="block text-sm font-semibold text-slate-700 mb-1"
          for="password"
        >
          Password
        </label>
        <input
          bind:value={password}
          type="password"
          id="password"
          required
          placeholder="••••••••"
          class="w-full px-4 py-2 rounded-lg border border-slate-200 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-hidden transition-all"
        />
      </div>

      <button
        type="submit"
        disabled={loading}
        class="w-full bg-orange-600 hover:bg-orange-700 text-white font-bold py-3 rounded-lg shadow-lg hover:shadow-orange-200 transform active:scale-95 transition-all disabled:opacity-50 disabled:cursor-not-allowed"
      >
        {loading ? 'Authenticating...' : 'Sign In'}
      </button>

      {#if message.text}
        <div
          class="mt-4 p-3 rounded-lg text-center text-sm font-medium {message.type ===
          'success'
            ? 'bg-green-50 text-green-700 border border-green-200'
            : 'bg-red-50 text-red-700 border border-red-200'}"
        >
          {message.text}
        </div>
      {/if}

      <div class="flex items-center justify-between mt-6">
        <hr class="w-full border-slate-200" />
        <span class="px-3 text-sm text-slate-400">or</span>
        <hr class="w-full border-slate-200" />
      </div>

      <p class="text-center text-sm text-slate-500 mt-4">
        Don't have an account?
        <button
          type="button"
          onclick={() => (currentView = 'register')}
          class="text-orange-600 font-semibold hover:underline"
        >
          Create Account
        </button>
      </p>
    </form>
  </div>
</div>
