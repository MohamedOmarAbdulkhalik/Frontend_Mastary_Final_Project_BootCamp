<template>
  <AdminLayout>
    <div class="container mx-auto py-10 flex flex-col items-center gap-10">
      <h2 class="text-3xl p-4 font-extrabold text-gray-900 text-center">
        Manage Expenses
      </h2>

      <!-- select project -->
      <div
        class="bg-white dark:bg-gray-900 p-6 rounded-xl shadow-lg max-w-lg w-full"
      >
        <h3
          class="text-lg font-semibold mb-4 text-gray-800 dark:text-white text-center"
        >
          Select a Project
        </h3>

        <select
          v-model="selectedProjectId"
          class="w-full p-2.5 border rounded-lg focus:ring-2 focus:ring-blue-500"
          @change="loadProjectExpenses"
        >
          <option value="">-- Choose Project --</option>
          <option v-for="p in projects" :key="p.id" :value="p.id">
            {{ p.name }}
          </option>
        </select>
      </div>

      <!-- when selecting project -->
      <div
        v-if="selectedProject"
        class="bg-white dark:bg-gray-900 p-6 rounded-xl shadow-lg max-w-3xl w-full"
      >
        <h3
          class="text-2xl font-bold mb-4 text-gray-900 dark:text-white text-center"
        >
          Expenses for "{{ selectedProject.name }}"
        </h3>

        <p class="text-center text-sm mb-6 text-gray-700 dark:text-gray-300">
          <strong>Funds Received:</strong> ${{ selectedProject.funds_received }} |
          <strong>Current Expenses:</strong> ${{ totalExpenses }} |
          <strong>Remaining:</strong>
          ${{ selectedProject.funds_received - totalExpenses }}
        </p>

        <!-- expenses table -->
        <table class="w-full border border-gray-300 mb-8">
          <thead class="bg-gray-200 dark:bg-gray-700">
            <tr>
              <th class="p-2 border">Description</th>
              <th class="p-2 border">Amount ($)</th>
              <th class="p-2 border">Date</th>
              <th class="p-2 border">Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="exp in expenses" :key="exp.id">
              <td class="border p-2">{{ exp.description }}</td>
              <td class="border p-2">${{ exp.amount }}</td>
              <td class="border p-2">{{ formatDate(exp.date) }}</td>
              <td class="border p-2 flex gap-2 justify-center">
                <button
                  @click="editExpense(exp)"
                  class="bg-yellow-500 hover:bg-yellow-600 text-white px-3 py-1 rounded"
                >
                  Edit
                </button>
                <button
                  @click="deleteExpense(exp.id)"
                  class="bg-red-600 hover:bg-red-700 text-white px-3 py-1 rounded"
                >
                  Delete
                </button>
              </td>
            </tr>
            <tr v-if="expenses.length === 0">
              <td colspan="4" class="text-center text-gray-500 p-3">
                No expenses yet.
              </td>
            </tr>
          </tbody>
        </table>

        <!-- form to add expenses and edit it-->
        <form @submit.prevent="saveExpense" class="space-y-3">
          <input
            v-model="expenseForm.description"
            type="text"
            placeholder="Expense Description"
            class="w-full p-2.5 border rounded-lg focus:ring-2 focus:ring-blue-500"
            required
          />
          <input
            v-model.number="expenseForm.amount"
            type="number"
            min="1"
            step="0.01"
            placeholder="Expense Amount ($)"
            class="w-full p-2.5 border rounded-lg focus:ring-2 focus:ring-blue-500"
            required
          />

          <p v-if="errorMessage" class="text-red-600 text-sm">
            {{ errorMessage }}
          </p>

          <button
            type="submit"
            class="w-full bg-blue-700 hover:bg-blue-800 text-white font-semibold py-2.5 rounded-lg transition"
          >
            {{ editingExpenseId ? "Update Expense" : "Add Expense" }}
          </button>
        </form>
      </div>
    </div>
  </AdminLayout>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import AdminLayout from "./components/AdminLayout.vue";

const projects = ref([]);
const expenses = ref([]);
const selectedProjectId = ref("");
const selectedProject = ref(null);
const expenseForm = ref({ description: "", amount: null });
const editingExpenseId = ref(null);
const errorMessage = ref("");

const API_BASE = "http://molocal/4-%20Backend-Phase/Final_Project/public";
const EXPENSES_API = `${API_BASE}/expenses`;
const PROJECTS_API = `${API_BASE}/project`;

// computed properties
const totalExpenses = computed(() => {
  return expenses.value.reduce((total, exp) => total + parseFloat(exp.amount), 0);
});

// load projects
const loadProjects = async () => {
  try {
    const res = await fetch(`${PROJECTS_API}/list`);
    const data = await res.json();
    if (data.status === "success") {
      projects.value = data.projects;
    }
  } catch (e) {
    console.error("Error loading projects:", e);
  }
};

// load expenses for selected project
const loadProjectExpenses = async () => {
  if (!selectedProjectId.value) return;
  
  try {
    const res = await fetch(`${EXPENSES_API}/list/${selectedProjectId.value}`);
    const data = await res.json();
    
    if (data.status === "success") {
      expenses.value = data.expenses;
      // Find the selected project
      selectedProject.value = projects.value.find(p => p.id === parseInt(selectedProjectId.value));
    }
  } catch (e) {
    console.error("Error loading expenses:", e);
  }
};

// save expense
const saveExpense = async () => {
  if (!selectedProject.value) return;

  // Check if expense exceeds available funds
  const currentTotal = totalExpenses.value;
  const newAmount = expenseForm.value.amount;
  const oldAmount = editingExpenseId.value 
    ? expenses.value.find(e => e.id === editingExpenseId.value)?.amount || 0 
    : 0;
  
  const newTotal = currentTotal - oldAmount + newAmount;

  if (newTotal > selectedProject.value.funds_received) {
    errorMessage.value = "Expense exceeds available funds!";
    return;
  }

  errorMessage.value = "";

  try {
    let url, method, body;

    if (editingExpenseId.value) {
      // Update existing expense
      url = `${EXPENSES_API}/update/${editingExpenseId.value}`;
      method = "POST";
      body = {
        description: expenseForm.value.description,
        amount: expenseForm.value.amount
      };
    } else {
      // Add new expense
      url = `${EXPENSES_API}/add/${selectedProject.value.id}`;
      method = "POST";
      body = {
        description: expenseForm.value.description,
        amount: expenseForm.value.amount,
        date: new Date().toISOString()
      };
    }

    const res = await fetch(url, {
      method,
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(body)
    });

    const data = await res.json();
    
    if (data.status === "success") {
      await loadProjectExpenses(); // Reload expenses
      expenseForm.value = { description: "", amount: null };
      editingExpenseId.value = null;
    } else {
      alert(data.message || "Error saving expense");
    }
  } catch (e) {
    console.error("Error saving expense:", e);
    alert("Error connecting to server");
  }
};

// delete expense
const deleteExpense = async (id) => {
  if (!confirm("Are you sure you want to delete this expense?")) return;

  try {
    const res = await fetch(`${EXPENSES_API}/delete/${id}`, {
      method: "POST"
    });

    const data = await res.json();
    
    if (data.status === "success") {
      await loadProjectExpenses(); // Reload expenses
    } else {
      alert(data.message || "Error deleting expense");
    }
  } catch (e) {
    console.error("Error deleting expense:", e);
    alert("Error connecting to server");
  }
};

// edit expense
const editExpense = (expense) => {
  expenseForm.value = { 
    description: expense.description, 
    amount: parseFloat(expense.amount) 
  };
  editingExpenseId.value = expense.id;
};

// format date
const formatDate = (dateString) => {
  return new Date(dateString).toLocaleDateString();
};

// initialize
onMounted(() => {
  loadProjects();
});
</script>