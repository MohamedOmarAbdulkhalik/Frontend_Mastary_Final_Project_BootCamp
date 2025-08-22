<template>
  <AdminLayout>
    <div class="min-h-screen flex flex-col items-center px-4 py-10">
      <h2 class="text-3xl md:text-4xl p-4 font-extrabold text-gray-900 mb-8 text-center">
        Manage Users
      </h2>

      <!-- User Form -->
      <div
        class="bg-white dark:bg-gray-900 p-6 rounded-xl shadow-lg w-full max-w-md border border-gray-200 dark:border-gray-700"
      >
        <h3 class="text-lg font-semibold mb-5 text-gray-800 dark:text-white text-center">
          {{ editIndex !== null ? "Edit User" : "Add New User" }}
        </h3>

        <form @submit.prevent="saveUser" class="space-y-4">
          <input
            v-model="form.full_name"
            type="text"
            placeholder="Full Name"
            class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none"
            required
          />

          <input
            v-model="form.email"
            type="email"
            placeholder="Email"
            class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none"
            required
          />

          <input
            v-if="editIndex === null"
            v-model="form.password"
            type="password"
            placeholder="Password"
            class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none"
            required
          />

          <div class="flex items-center gap-2">
            <input
              type="checkbox"
              v-model="form.is_active"
              id="active"
              class="w-5 h-5"
            />
            <label for="active" class="text-gray-700 dark:text-gray-300">
              Active
            </label>
          </div>

          <button
            type="submit"
            class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 rounded-lg transition"
          >
            {{ editIndex !== null ? "Update User" : "Add User" }}
          </button>
        </form>
      </div>

      <!-- Users List -->
      <div class="mt-14 w-full">
        <h3 class="text-2xl p-4 font-bold text-gray-800 dark:text-white mb-6 text-center">
          Users List
        </h3>

        <div class="overflow-x-auto">
          <table
            class="w-full border-collapse border border-gray-300 dark:border-gray-700"
          >
            <thead>
              <tr class="bg-gray-100 dark:bg-gray-800 text-center">
                <th class="border p-2">Name</th>
                <th class="border p-2">Email</th>
                <th class="border p-2">Active</th>
                <th class="border p-2">Action</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(user, index) in users"
                :key="user.user_id"
                class="text-center"
              >
                <td class="border p-2">{{ user.full_name }}</td>
                <td class="border p-2">{{ user.email }}</td>
                <td class="border p-2">
                  <span
                    :class="user.is_active ? 'text-green-600' : 'text-red-600'"
                  >
                    {{ user.is_active ? "Active" : "Inactive" }}
                  </span>
                </td>
                <td class="border p-2 flex gap-2 justify-center">
                  <button
                    @click="editUser(index)"
                    class="bg-yellow-500 hover:bg-yellow-600 text-white px-3 py-1 rounded"
                  >
                    Edit
                  </button>
                  <button
                    @click="deleteUser(index)"
                    class="bg-red-600 hover:bg-red-700 text-white px-3 py-1 rounded"
                  >
                    Delete
                  </button>
                </td>
              </tr>
              <tr v-if="users.length === 0">
                <td colspan="4" class="border p-3 text-gray-500">
                  No users added yet.
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </AdminLayout>
</template>

<script setup>
import { ref, onMounted } from "vue";
import AdminLayout from "./components/AdminLayout.vue";

const users = ref([]);
const editIndex = ref(null);

const form = ref({
  user_id: null,
  full_name: "",
  email: "",
  password: "",
  is_active: true,
});

const API_BASE = "http://molocal/4-%20Backend-Phase/Final_Project/public/user";

// ===== Fetch Users =====
const fetchUsers = async () => {
  try {
    const res = await fetch(`${API_BASE}/list`);
    const data = await res.json();
    if (data.status === "success") {
      users.value = data.users.map(user => ({
        ...user,
        is_active: Boolean(user.is_active) // التحويل إلى boolean
      }));
    } else {
      console.error(data.message);
    }
  } catch (e) {
    console.error("Error fetching users:", e);
  }
};

onMounted(fetchUsers);

// ===== Save User =====
const saveUser = async () => {
  try {
    let url = `${API_BASE}/add`;
    let method = "POST";
    let body = { ...form.value };

    if (editIndex.value !== null) {
      // 
      url = `${API_BASE}/update/${form.value.user_id}`;
      method = "POST";
      if (!body.password) delete body.password; 
    }

    const res = await fetch(url, {
      method,
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(body),
    });

    const data = await res.json();
    if (data.status === "success") {
      alert(data.message);
      fetchUsers();
      resetForm();
    } else {
      alert(data.message || "حدث خطأ");
    }
  } catch (e) {
    console.error("Error saving user:", e);
    alert("حدث خطأ أثناء الاتصال بالـ backend");
  }
};

// ===== Edit User =====
const editUser = (index) => {
  form.value = { ...users.value[index] };
  form.value.password = ""; 
  editIndex.value = index;
};

// ===== Delete User =====
const deleteUser = async (index) => {
  if (!confirm("Are you sure you want to delete this user?")) return;

  try {
    const userId = users.value[index].user_id;
    const res = await fetch(`${API_BASE}/delete/${userId}`, {
      method: "POST",
    });
    const data = await res.json();
    if (data.status === "success") {
      alert(data.message);
      fetchUsers();
    } else {
      alert(data.message || "حدث خطأ أثناء الحذف");
    }
  } catch (e) {
    console.error("Error deleting user:", e);
    alert("حدث خطأ أثناء الاتصال بالـ backend");
  }
};

// ===== Reset Form =====
const resetForm = () => {
  editIndex.value = null;
  form.value = { user_id: null, full_name: "", email: "", password: "", is_active: true };
};
</script>
