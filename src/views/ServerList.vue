<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex justify-between items-center mb-6">
      <h1 class="text-2xl font-bold text-gray-900">Servers</h1>
      <button
        @click="openAddModal"
        class="inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md shadow-sm text-white bg-primary-600 hover:bg-primary-700"
      >
        + Add Server
      </button>
    </div>

    <!-- Loading State -->
    <div v-if="loading" class="text-center py-12">
      <p class="text-gray-500">Loading servers...</p>
    </div>

    <!-- Empty State -->
    <div v-else-if="servers.length === 0" class="bg-white shadow overflow-hidden sm:rounded-md">
      <div class="px-4 py-12 text-center text-gray-500">
        <p class="text-lg">No servers configured</p>
        <p class="text-sm mt-2">Add your first server to start deploying</p>
      </div>
    </div>

    <!-- Server Grid -->
    <div v-else class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <div
        v-for="server in servers"
        :key="server.id"
        class="bg-white overflow-hidden shadow rounded-lg hover:shadow-lg transition-shadow"
      >
        <div class="p-5">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-medium text-gray-900 truncate">{{ server.name }}</h3>
            <span
              :class="statusClass(server.status)"
              class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium"
            >
              {{ server.status }}
            </span>
          </div>
          
          <div class="space-y-2 text-sm text-gray-600">
            <div class="flex items-center">
              <span class="font-medium w-20">IP:</span>
              <span>{{ server.ip_address }}</span>
            </div>
            <div class="flex items-center">
              <span class="font-medium w-20">User:</span>
              <span>{{ server.ssh_username }}</span>
            </div>
            <div v-if="server.cpu_info" class="flex items-center">
              <span class="font-medium w-20">CPU:</span>
              <span class="truncate">{{ server.cpu_info }}</span>
            </div>
            <div v-if="server.ram_info" class="flex items-center">
              <span class="font-medium w-20">RAM:</span>
              <span>{{ server.ram_info }}</span>
            </div>
          </div>

          <div class="mt-4 flex space-x-2">
            <button
              @click="testConnection(server.id)"
              :disabled="testingServer === server.id"
              class="flex-1 px-3 py-2 border border-gray-300 rounded-md text-sm font-medium text-gray-700 bg-white hover:bg-gray-50 disabled:opacity-50"
            >
              {{ testingServer === server.id ? 'Testing...' : 'Test' }}
            </button>
            <button
              @click="openEditModal(server)"
              class="flex-1 px-3 py-2 border border-gray-300 rounded-md text-sm font-medium text-gray-700 bg-white hover:bg-gray-50"
            >
              Edit
            </button>
            <button
              @click="confirmDelete(server)"
              class="px-3 py-2 border border-red-300 rounded-md text-sm font-medium text-red-700 bg-white hover:bg-red-50"
            >
              Delete
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Add/Edit Modal -->
    <div v-if="showModal" class="fixed z-10 inset-0 overflow-y-auto">
      <div class="flex items-center justify-center min-h-screen px-4">
        <div class="fixed inset-0 bg-gray-500 bg-opacity-75 transition-opacity" @click="closeModal"></div>
        
        <div class="relative bg-white rounded-lg max-w-lg w-full p-6">
          <h3 class="text-lg font-medium text-gray-900 mb-4">
            {{ editingServer ? 'Edit Server' : 'Add New Server' }}
          </h3>

          <form @submit.prevent="submitForm" class="space-y-4">
            <div>
              <label class="block text-sm font-medium text-gray-700">Server Name</label>
              <input
                v-model="formData.name"
                type="text"
                required
                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700">IP Address</label>
              <input
                v-model="formData.ip_address"
                type="text"
                required
                placeholder="192.168.1.100"
                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700">SSH Port</label>
              <input
                v-model="formData.ssh_port"
                type="number"
                required
                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700">SSH Username</label>
              <input
                v-model="formData.ssh_username"
                type="text"
                required
                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700">SSH Password</label>
              <input
                v-model="formData.ssh_password"
                type="password"
                :required="!editingServer"
                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
              />
              <p v-if="editingServer" class="mt-1 text-xs text-gray-500">Leave blank to keep current password</p>
            </div>

            <div class="grid grid-cols-3 gap-4">
              <div>
                <label class="block text-sm font-medium text-gray-700">CPU Info</label>
                <input
                  v-model="formData.cpu_info"
                  type="text"
                  placeholder="4 cores"
                  class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
                />
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700">RAM</label>
                <input
                  v-model="formData.ram_info"
                  type="text"
                  placeholder="8GB"
                  class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
                />
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700">Storage</label>
                <input
                  v-model="formData.storage_info"
                  type="text"
                  placeholder="100GB"
                  class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary-500 focus:ring-primary-500"
                />
              </div>
            </div>

            <div class="flex justify-end space-x-3 pt-4">
              <button
                type="button"
                @click="closeModal"
                class="px-4 py-2 border border-gray-300 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-50"
              >
                Cancel
              </button>
              <button
                type="submit"
                :disabled="submitting"
                class="px-4 py-2 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-primary-600 hover:bg-primary-700 disabled:opacity-50"
              >
                {{ submitting ? 'Saving...' : (editingServer ? 'Update' : 'Create') }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { serversAPI } from '../services/api';

const servers = ref([]);
const loading = ref(false);
const showModal = ref(false);
const editingServer = ref(null);
const submitting = ref(false);
const testingServer = ref(null);

const formData = ref({
  name: '',
  ip_address: '',
  ssh_port: 22,
  ssh_username: '',
  ssh_password: '',
  cpu_info: '',
  ram_info: '',
  storage_info: ''
});

const statusClass = (status) => {
  const classes = {
    online: 'bg-green-100 text-green-800',
    offline: 'bg-gray-100 text-gray-800',
    error: 'bg-red-100 text-red-800'
  };
  return classes[status] || classes.offline;
};

const fetchServers = async () => {
  loading.value = true;
  try {
    const response = await serversAPI.getAll();
    servers.value = response.data.data;
  } catch (error) {
    console.error('Failed to fetch servers:', error);
    alert('Failed to fetch servers');
  } finally {
    loading.value = false;
  }
};

const openAddModal = () => {
  editingServer.value = null;
  formData.value = {
    name: '',
    ip_address: '',
    ssh_port: 22,
    ssh_username: '',
    ssh_password: '',
    cpu_info: '',
    ram_info: '',
    storage_info: ''
  };
  showModal.value = true;
};

const openEditModal = (server) => {
  editingServer.value = server;
  formData.value = {
    name: server.name,
    ip_address: server.ip_address,
    ssh_port: server.ssh_port,
    ssh_username: server.ssh_username,
    ssh_password: '',
    cpu_info: server.cpu_info || '',
    ram_info: server.ram_info || '',
    storage_info: server.storage_info || ''
  };
  showModal.value = true;
};

const closeModal = () => {
  showModal.value = false;
  editingServer.value = null;
};

const submitForm = async () => {
  submitting.value = true;
  try {
    if (editingServer.value) {
      await serversAPI.update(editingServer.value.id, formData.value);
      alert('Server updated successfully');
    } else {
      await serversAPI.create(formData.value);
      alert('Server created successfully');
    }
    closeModal();
    fetchServers();
  } catch (error) {
    console.error('Failed to save server:', error);
    alert(error.response?.data?.message || 'Failed to save server');
  } finally {
    submitting.value = false;
  }
};

const testConnection = async (serverId) => {
  testingServer.value = serverId;
  try {
    const response = await serversAPI.testConnection(serverId);
    alert('Connection successful!\n\n' + response.data.data.systemInfo);
    fetchServers();
  } catch (error) {
    console.error('Connection test failed:', error);
    alert(error.response?.data?.message || 'Connection test failed');
    fetchServers();
  } finally {
    testingServer.value = null;
  }
};

const confirmDelete = async (server) => {
  if (confirm(`Are you sure you want to delete server "${server.name}"?`)) {
    try {
      await serversAPI.delete(server.id);
      alert('Server deleted successfully');
      fetchServers();
    } catch (error) {
      console.error('Failed to delete server:', error);
      alert(error.response?.data?.message || 'Failed to delete server');
    }
  }
};

onMounted(() => {
  fetchServers();
});
</script>