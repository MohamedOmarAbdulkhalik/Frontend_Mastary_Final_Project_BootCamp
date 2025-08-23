<template>
    <AdminLayout>
    <div class="min-h-screen flex flex-col items-center px-4 py-10">
        <h2 class="text-3xl md:text-4xl p-4 font-extrabold text-gray-900 mb-8 text-center">
            Manage Projects
        </h2>

        <!-- Form -->
        <div
            class="bg-white dark:bg-gray-900 p-6 rounded-xl shadow-lg w-full max-w-md border border-gray-200 dark:border-gray-700">
            <h3 class="text-lg font-semibold mb-5 text-gray-800 dark:text-white text-center">
                {{ editIndex !== null ? "Edit Project" : "Add New Project" }}
            </h3>

            <form @submit.prevent="saveProject" class="space-y-4">
                <input v-model="form.name" type="text" placeholder="Project Name"
                    class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none" required />

                <textarea v-model="form.description" placeholder="Project Description" rows="3"
                    class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none resize-none"
                    required></textarea>

                <input v-model.number="form.needed_fund" type="number" placeholder="Needed Fund ($)"
                    class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none" required />

                <button type="submit"
                    class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 rounded-lg transition">
                    {{ editIndex !== null ? "Update Project" : "Add Project" }}
                </button>
            </form>
        </div>

        <!-- -->
        <div class="mt-14 w-full">
            <h3 class="text-2xl p-4 font-bold text-gray-800 dark:text-white mb-6 text-center">
                Projects List
            </h3>

            <!-- show projects -->
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div v-for="(project, index) in projects" :key="project.id"
                    class="bg-white dark:bg-gray-800 rounded-xl shadow-md border border-gray-200 dark:border-gray-700 p-5 transition hover:shadow-lg">
                    <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-2">
                        {{ project.name }}
                    </h3>
                    <p class="text-gray-600 dark:text-gray-300 mb-4 text-sm leading-relaxed">
                        {{ project.description }}
                    </p>

                    <div class="space-y-1 text-sm mb-4 bg-gray-100 dark:bg-gray-700 p-3 rounded-lg">
                        <p><span class="font-semibold">Needed Fund:</span> ${{ project.needed_fund }}</p>
                        <p><span class="font-semibold">Funds Received:</span> ${{ project.fundsReceived }}</p>
                        <p><span class="font-semibold">Expenses:</span> ${{ project.expenses }}</p>
                    </div>

                    <div class="flex gap-3">
                        <button @click="editProject(index)"
                            class="flex-1 bg-yellow-500 hover:bg-yellow-600 text-white py-2 rounded-lg transition">
                            ✏️ Edit
                        </button>
                        <button @click="deleteProject(index)"
                            class="flex-1 bg-red-600 hover:bg-red-700 text-white py-2 rounded-lg transition">
                            🗑 Delete
                        </button>
                        <button @click="viewProject(project.id)"
                            class="flex-1 bg-blue-500 hover:bg-blue-600 text-white py-2 rounded-lg transition">
                            🔍 View
                        </button>
                    </div>
                </div>
            </div>

            <p v-if="projects.length === 0" class="text-center text-gray-500 mt-10">
                No projects added yet.
            </p>
        </div>
    </div>
    </AdminLayout>
</template>

<script setup>
import { ref, onMounted } from "vue";
import AdminLayout from "./components/AdminLayout.vue";
import { useRouter } from "vue-router";

const router = useRouter();
const projects = ref([]);
const editIndex = ref(null);

const form = ref({
    id: null,
    name: "",
    description: "",
    needed_fund: null,
    fundsReceived: 0,
    expenses: 0,
});

const API_BASE = "http://molocal/4-%20Backend-Phase/Final_Project/public/project";

// ===== Fetch Projects =====
const fetchProjects = async () => {
    try {
        const res = await fetch(`${API_BASE}/list`);
        const data = await res.json();
        if (data.status === "success") {
            projects.value = data.projects;
        } else {
            console.error(data.message);
        }
    } catch (e) {
        console.error("Error fetching projects:", e);
    }
};

onMounted(fetchProjects);

// ===== Save Project =====
const saveProject = async () => {
    try {
        let url = `${API_BASE}/add`;
        let method = "POST";
        let body = { 
            name: form.value.name,
            description: form.value.description,
            needed_fund: form.value.needed_fund
        };

        if (editIndex.value !== null) {
            url = `${API_BASE}/update/${form.value.id}`;
            method = "POST";
        }

        console.log("Sending request to:", url);
        console.log("Request body:", body);

        const res = await fetch(url, {
            method,
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(body),
        });

        // الحصول على النص الخام أولاً للتحقق
        const rawResponse = await res.text();
        console.log("Raw response:", rawResponse);
        
        try {
            const data = JSON.parse(rawResponse);
            if (data.status === "success") {
                alert(data.message);
                fetchProjects();
                resetForm();
            } else {
                alert(data.message || "حدث خطأ");
            }
        } catch (e) {
            console.error("JSON parse error:", e, "Raw response:", rawResponse);
            alert("استجابة غير متوقعة من الخادم: " + rawResponse.substring(0, 100));
        }
        
    } catch (e) {
        console.error("Error saving project:", e);
        alert("حدث خطأ أثناء الاتصال بالـ backend");
    }
};

// ===== Edit Project =====
const editProject = (index) => {
    form.value = { ...projects.value[index] };
    editIndex.value = index;
};

// ===== Delete Project =====
const deleteProject = async (index) => {
    if (!confirm("Are you sure you want to delete this project?")) return;

    try {
        const projectId = projects.value[index].id;
        const res = await fetch(`${API_BASE}/delete/${projectId}`, {
            method: "POST",
        });
        const data = await res.json();
        if (data.status === "success") {
            alert(data.message);
            fetchProjects();
        } else {
            alert(data.message || "حدث خطأ أثناء الحذف");
        }
    } catch (e) {
        console.error("Error deleting project:", e);
        alert("حدث خطأ أثناء الاتصال بالـ backend");
    }
};

// ===== View Project =====
const viewProject = (id) => {
    router.push(`/ProjectDetails/${id}`);
};

// ===== Reset Form =====
const resetForm = () => {
    editIndex.value = null;
    form.value = { id: null, name: "", description: "", needed_fund: null, fundsReceived: 0, expenses: 0 };
};
</script>