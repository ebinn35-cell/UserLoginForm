<!-- UserDetails.vue   -->
<template>
  <div class="container">
    <div class="page">
      <div class="users-table">
        <div class="table-header">
          <h2>Users</h2>

          <div class="search-bar">
            <input v-model="search" type="text" placeholder="Search by name..." class="search-input"/>
          </div>
          <button @click="displayAdduser" class="btn-back">Add User</button>
        </div>

        <table>
          <thead>
            <tr>
              <th>Photo</th>
              <th @click="toggleSort('name')" class="sortable">
                Name 
                <i v-if="sortColumn === 'name' && sortDirection === 'asc'" class="fas fa-sort-up"></i>
                <i v-else-if="sortColumn === 'name' && sortDirection === 'desc'" class="fas fa-sort-down"></i>
                <i v-else class="fas fa-sort"></i>
              </th>
            
              <th @click="toggleSort('email')" class="sortable">
                Email
                <i v-if="sortColumn === 'email' && sortDirection === 'asc'" class="fas fa-sort-up"></i>
                <i v-else-if="sortColumn === 'email' &&  sortDirection === 'desc'" class="fas fa-sort-down"></i>
                <i v-else class="fas fa-sort"></i>
              </th>

              <th @click="toggleSort('phone')" class="sortable">
                Contact
                <i v-if="sortColumn === 'phone' && sortDirection === 'asc'" class="fas fa-sort-up"></i>
                <i v-else-if="sortColumn === 'phone' && sortDirection === 'desc'" class="fas fa-sort-down"></i>
                <i v-else class="fas fa-sort"></i>
              </th>

               <th @click="toggleSort('role')" class="sortable">
                Contact
                <i v-if="sortColumn === 'role'&& sortDirection === 'asc'" class="fas fa-sort-up"></i>
                <i v-else-if="sortColumn === 'role' && sortDirection === 'desc'" class="fas fa-sort-down"></i>
                <i v-else class="fas fa-sort"></i>
              </th>

             
             
              <th>Actions</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="u in filteredUsers" :key="u.id">
              <td>
                <div v-if="editingId === u.id" class="photo-edit-container">
                  <img v-if="editCache.photo" :src="editCache.photo" alt="User photo" class="user-photo-small"/>
                  <div v-else class="photo-placeholder-small">No photo</div>
                  <input type="file" :ref="'photoInput' + u.id" accept="image/*" @change="handleEditPhotoUpload($event, u.id)" class="file-input"/>
                  <button type="button" @click="$refs['photoInput' + u.id][0].click()" class="btn-change-photo">
                    Change
                  </button>
                </div>
                <img v-else-if="u.photo" :src="u.photo" alt="User photo" class="user-photo"/>
                <div v-else class="photo-placeholder">No photo</div>
              </td>

              <td>
                <input v-if="editingId === u.id" v-model="editCache.name" class="edit-input"/>
                <span v-else>{{ u.name }}</span>
              </td>

              <td>
                <input v-if="editingId === u.id" v-model="editCache.email" class="edit-input"/>
                <span v-else>{{ u.email }}</span>
              </td>
              
              <td>
                <vue-tel-input v-if="editingId === u.id" v-model="editCache.phone" defaultCountry="IN" class="edit-input"/>
                <span v-else>{{ u.phone }}</span>
              </td>

              <td>
                <select v-if="editingId === u.id" v-model="editCache.role" class="edit-select">
                  <option value="user">User</option>
                  <option value="admin">Admin</option>
                  <option value="manager">Manager</option>
                </select>
                <span v-else class="role-badge" :class="u.role">{{ u.role }}</span>
              </td>

              <td class="actions">
                <template v-if="editingId === u.id">
                  <button @click="saveEdit(u.id)" class="btn-save">Save</button>
                  <button @click="cancelEdit" class="btn-cancel">Cancel</button>
                </template>
                <template v-else>
                  <button @click="editUser(u)" class="btn-edit">Edit</button>
                  <button @click="deleteUser(u.id)" class="btn-delete">Delete</button>
                </template>
              </td>
            </tr>
          </tbody>
        </table>

        <div class="out">
          <button class="log-out" @click="logout">LogOut</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'UserDetails',

  data() {
    return {
      name: '',
      email: '',
      phone: '',
      role: 'user',
      photo: '',
      errors: {},
      users: [],
      editingId: null,
      editCache: {},
      search: '',
      page: localStorage.getItem('page') || 'form',
      api: 'http://localhost:3000/api/users',
      sortColumn: null,
      sortDirection: null, 
    }
  },

  created() {
    console.log('created')
  },

  computed: {
    filteredUsers() {
      const q = this.search.toLowerCase().trim()
      let filtered = q
        ? this.users.filter(u => u.name.toLowerCase().includes(q))
        : [...this.users]

      // Apply sorting
      if (this.sortColumn && this.sortDirection) {
        filtered.sort((a, b) => {
          const aVal = (a[this.sortColumn]).toString().toLowerCase()
          const bVal = (b[this.sortColumn]).toString().toLowerCase()
          
          if (aVal < bVal) return this.sortDirection === 'asc' ? -1 : 1
          if (aVal > bVal) return this.sortDirection === 'asc' ? 1 : -1
          return 0
        })
      }

      return filtered
    },
    isLoggedIn() {
      return !!localStorage.getItem('loggedInUser');
    }
  },

  watch: {
    page(newPage) {
      localStorage.setItem('page', newPage)
    },
  },

  methods: {
    toggleSort(column) {
      if (this.sortColumn === column) {
        // Cycle through: asc -> desc -> clear
        if (this.sortDirection === 'asc') {
          this.sortDirection = 'desc'
        } else if (this.sortDirection === 'desc') {
          this.sortDirection = null
          this.sortColumn = null
        }
      } else {
        // New column, start with ascending
        this.sortColumn = column
        this.sortDirection = 'asc'
      }
    },

    displayAdduser() {
      this.$router.push({ path: '/create' })
    },

    handleEditPhotoUpload(event) {
      const file = event.target.files[0]
      if (!file) return

      if (!file.type.startsWith('image/')) {
        alert('Please select an image file')
        return
      }

      const reader = new FileReader()
      reader.onload = (e) => {
        this.editCache.photo = e.target.result
      }
      reader.readAsDataURL(file)
    },

    validate() {
      this.errors = {}
      if (!this.name.trim()) this.errors.name = 'Name is required'
      if (!this.email.trim()) this.errors.email = 'Email is required'
      else if (!/^\S+@\S+\.\S+$/.test(this.email))
        this.errors.email = 'Email is invalid'
      if (!this.phone || this.phone.length < 10) {
        this.errors.phone = 'Valid phone number is required';
      }

      const isValid = Object.keys(this.errors).length === 0;
      if (isValid) {
        this.$router.push({ path: '/user' });
      }
      return isValid;
    },

    async fetchUsers() {
      try {
        const res = await fetch(this.api)
        const data = await res.json()
        this.users = Array.isArray(data)
          ? data.map(u => ({ id: u._id ?? u.id, ...u }))
          : []
      } catch (err) {
        console.error(err)
        alert('Failed to fetch users. Start backend server!')
      }
    },

    async addUser() {
      if (!this.validate()) return;
      try {
        const userData = {
          name: this.name,
          email: this.email,
          phone: this.phone,
          role: this.role,
          photo: this.photo
        };

        localStorage.setItem('loggedInUser', JSON.stringify(userData));

        await fetch(this.api, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(userData),
        });

        this.name = '';
        this.email = '';
        this.phone = '';
        this.role = 'user';
        this.photo = '';

        await this.fetchUsers();
        this.page = 'table';
      } catch (err) {
        console.error(err);
        alert('Failed to save user.');
      }
    },

    async deleteUser(id) {
      if (!confirm('Are you sure you want to delete this user?')) return
      try {
        await fetch(`${this.api}/${id}`, { method: 'DELETE' })
        this.users = this.users.filter(u => u.id !== id)
      } catch (err) {
        console.error(err)
        alert('Failed to delete user.')
      }
    },

    editUser(u) {
      this.editingId = u.id
      this.editCache = { ...u }
    },

    async saveEdit(id) {
      try {
        await fetch(`${this.api}/${id}`, {
          method: 'PATCH',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(this.editCache),
        })
        this.editingId = null
        this.editCache = {}
        await this.fetchUsers()
      } catch (err) {
        console.error(err)
        alert('Failed to update user.')
      }
    },

    cancelEdit() {
      this.editingId = null
      this.editCache = {}
    },

    logout() {
      localStorage.removeItem('loggedInUser')
      this.$router.push({ path: '/' })
    }
  },

  mounted() {
    this.fetchUsers()

    const storedUser = localStorage.getItem('loggedInUser')
    if (storedUser) {
      this.page = 'table'
    } else {
      this.page = 'form'
    }
  },
}
</script>

<style scoped>
@import '../assets/style.css';

</style>