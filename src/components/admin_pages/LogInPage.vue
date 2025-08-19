 <template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100">
    <form @submit.prevent="login"
          class="bg-white p-8 rounded shadow-md w-full max-w-md space-y-6">
      <h1 class="text-2xl font-bold text-center">تسجيل الدخول</h1>
      <div>
        <label class="block text-sm mb-1" for="email">البريد الإلكتروني</label>
        <input type="email" v-model="email" id="email" required
               class="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"/>
      </div>
      <div>
        <label class="block text-sm mb-1" for="password">كلمة السر</label>
        <input type="password" v-model="password" id="password" required
               class="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"/>
      </div>
      <button type="submit"
              class="w-full py-2 px-4 bg-blue-600 text-white font-semibold rounded hover:bg-blue-700">
        تسجيل الدخول
      </button>
      <p v-if="error" class="text-red-500 text-center">{{ error }}</p>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';

const email = ref('');
const password = ref('');
const error = ref('');
const router = useRouter();

async function login() {
  error.value = '';
  try {
    const res = await fetch('http://molocal/4-%20Backend-Phase/Final_Project/public/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email: email.value, password: password.value })
    });
    const data = await res.json();
    if (data.status === 'success') {
      localStorage.setItem('token', data.token);  // أو استخدم Cookie HTTP-only
      // optionally store user data
      router.push('/dashboard');
    } else {
      error.value = data.message || 'فشل تسجيل الدخول';
    }
    console.log(data);
  } catch (e) {
    console.error(e);
    error.value = 'حدث خطأ أثناء الاتصال';
  }
}
</script> 


