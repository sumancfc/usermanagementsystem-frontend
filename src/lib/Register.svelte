<script lang="ts">
  let { currentView = $bindable<string>() } = $props();

  let formData = $state({
    username: '',
    email: '',
    password: '',
    confirmPassword: '',
  });

  let loading = $state(false);
  let message = $state({ text: '', type: '' });

  async function handleRegister(event: Event) {
    event.preventDefault();

    if (formData.password !== formData.confirmPassword) {
      message = { text: 'Passwords do not match!', type: 'error' };
      return;
    }

    loading = true;
    message = { text: '', type: '' };

    try {
      const response = await fetch('/api/v1/users/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          username: formData.username,
          email: formData.email,
          password: formData.password,
        }),
      });

      const data = await response.json();

      if (response.ok) {
        message = {
          text: data.message || '✅ Account created!',
          type: 'success',
        };
        formData = {
          username: '',
          email: '',
          password: '',
          confirmPassword: '',
        };
      } else {
        message = {
          text: data.message || '❌ Registration failed.',
          type: 'error',
        };
      }
    } catch (err) {
      message = {
        text: '❌ Server connection failed.',
        type: 'error',
      };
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
    <div class="bg-indigo-600 p-8 text-center">
      <h2 class="text-3xl font-extrabold text-white tracking-tight">
        Create Account
      </h2>
      <p class="text-indigo-100 mt-2">Join our management system today</p>
    </div>

    <form onsubmit={handleRegister} class="p-8 space-y-5">
      <div>
        <label
          class="block text-sm font-semibold text-slate-700 mb-1"
          for="username">Username</label
        >
        <input
          bind:value={formData.username}
          type="text"
          id="username"
          required
          class="w-full px-4 py-2 rounded-lg border border-slate-200 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all placeholder:text-slate-400"
          placeholder="johndoe"
        />
      </div>

      <div>
        <label
          class="block text-sm font-semibold text-slate-700 mb-1"
          for="email">Email Address</label
        >
        <input
          bind:value={formData.email}
          type="email"
          id="email"
          required
          class="w-full px-4 py-2 rounded-lg border border-slate-200 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all placeholder:text-slate-400"
          placeholder="john@example.com"
        />
      </div>

      <div class="grid grid-cols-2 gap-4">
        <div>
          <label
            class="block text-sm font-semibold text-slate-700 mb-1"
            for="password">Password</label
          >
          <input
            bind:value={formData.password}
            type="password"
            id="password"
            required
            class="w-full px-4 py-2 rounded-lg border border-slate-200 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all"
            placeholder="••••••••"
          />
        </div>
        <div>
          <label
            class="block text-sm font-semibold text-slate-700 mb-1"
            for="confirm">Confirm</label
          >
          <input
            bind:value={formData.confirmPassword}
            type="password"
            id="confirm"
            required
            class="w-full px-4 py-2 rounded-lg border border-slate-200 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all"
            placeholder="••••••••"
          />
        </div>
      </div>

      <button
        type="submit"
        disabled={loading}
        class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 rounded-lg shadow-lg hover:shadow-indigo-200 transform active:scale-95 transition-all disabled:opacity-50 disabled:cursor-not-allowed"
      >
        {loading ? 'Creating Account...' : 'Register Now'}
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

      <p class="text-center text-sm text-slate-500 mt-6">
        Already have an account?
        <a href="/login" class="text-indigo-600 font-semibold hover:underline"
          >Sign In</a
        >
      </p>
    </form>
  </div>
</div>
