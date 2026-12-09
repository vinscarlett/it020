<script setup>
import { computed, reactive, ref } from 'vue'

const activePage = ref('Products')
const search = ref('')
const showModal = ref(false)
const editingId = ref(null)
const form = reactive({
  name: '',
  category: 'Electronics',
  price: '',
  stock: '',
  status: 'Active',
})

const products = ref([
  { id: 1, name: 'Wireless Headphones', category: 'Electronics', price: 89.99, stock: 45, status: 'Active', color: '#dde6ff', icon: '🎧' },
  { id: 2, name: 'Smart Watch', category: 'Electronics', price: 129.99, stock: 28, status: 'Active', color: '#ece4ff', icon: '⌚' },
  { id: 3, name: 'Cotton T-Shirt', category: 'Fashion', price: 24.99, stock: 0, status: 'Out of stock', color: '#ffe5d8', icon: '👕' },
  { id: 4, name: 'Running Shoes', category: 'Sports', price: 74.99, stock: 19, status: 'Active', color: '#daf1e5', icon: '👟' },
  { id: 5, name: 'Desk Lamp', category: 'Home & Living', price: 39.99, stock: 12, status: 'Draft', color: '#fff0c9', icon: '💡' },
])

const orders = ref([
  { id: '#ORD-1001', customer: 'Olivia Martin', date: 'Dec 8, 2026', total: 219.98, status: 'Delivered', initials: 'OM' },
  { id: '#ORD-1002', customer: 'Jackson Lee', date: 'Dec 8, 2026', total: 74.99, status: 'Processing', initials: 'JL' },
  { id: '#ORD-1003', customer: 'Sophia Brown', date: 'Dec 7, 2026', total: 128.97, status: 'Shipped', initials: 'SB' },
  { id: '#ORD-1004', customer: 'Noah Williams', date: 'Dec 7, 2026', total: 39.99, status: 'Cancelled', initials: 'NW' },
  { id: '#ORD-1005', customer: 'Emma Davis', date: 'Dec 6, 2026', total: 154.98, status: 'Delivered', initials: 'ED' },
])

const categories = ref([
  { id: 1, name: 'Electronics', products: 24, icon: '🔌', color: '#dbe7ff' },
  { id: 2, name: 'Fashion', products: 38, icon: '👗', color: '#ffe1e7' },
  { id: 3, name: 'Sports', products: 16, icon: '⚽', color: '#daf1e5' },
  { id: 4, name: 'Home & Living', products: 21, icon: '🏠', color: '#fff0c9' },
])

const filteredProducts = computed(() =>
  products.value.filter((product) =>
    `${product.name} ${product.category}`.toLowerCase().includes(search.value.toLowerCase()),
  ),
)

function openCreate() {
  editingId.value = null
  Object.assign(form, { name: '', category: 'Electronics', price: '', stock: '', status: 'Active' })
  showModal.value = true
}

function openEdit(product) {
  editingId.value = product.id
  Object.assign(form, product)
  showModal.value = true
}

function saveProduct() {
  if (!form.name.trim()) return
  if (editingId.value) {
    const index = products.value.findIndex((item) => item.id === editingId.value)
    if (index !== -1) {
      products.value[index] = { ...products.value[index], ...form, price: Number(form.price), stock: Number(form.stock) }
    }
  } else {
    products.value.unshift({
      id: Date.now(),
      name: form.name,
      category: form.category,
      price: Number(form.price),
      stock: Number(form.stock),
      status: form.status,
      color: '#e7edff',
      icon: '📦',
    })
  }
  showModal.value = false
}

function deleteProduct(id) {
  products.value = products.value.filter((product) => product.id !== id)
}
</script>

<template>
  <div class="admin-shell">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-mark">S</div>
        <span>StoreAdmin</span>
      </div>

      <nav class="nav">
        <button class="nav-item" :class="{ active: activePage === 'Dashboard' }" @click="activePage = 'Dashboard'">
          <span class="nav-icon">▦</span> Dashboard
        </button>
        <button class="nav-item" :class="{ active: activePage === 'Products' }" @click="activePage = 'Products'">
          <span class="nav-icon">▣</span> Products
        </button>
        <button class="nav-item" :class="{ active: activePage === 'Categories' }" @click="activePage = 'Categories'">
          <span class="nav-icon">◇</span> Categories
        </button>
        <button class="nav-item" :class="{ active: activePage === 'Orders' }" @click="activePage = 'Orders'">
          <span class="nav-icon">▤</span> Orders
          <span class="nav-badge">5</span>
        </button>
      </nav>

      <div class="sidebar-bottom">
        <button class="nav-item"><span class="nav-icon">⚙</span> Settings</button>
        <div class="profile">
          <div class="avatar">AM</div>
          <div>
            <strong>Alex Morgan</strong>
            <small>Administrator</small>
          </div>
        </div>
      </div>
    </aside>

    <main class="main">
      <header class="topbar">
        <div class="page-title">
          <h1>{{ activePage }}</h1>
          <p v-if="activePage === 'Products'">Manage your product catalog</p>
          <p v-else-if="activePage === 'Orders'">Track and manage customer orders</p>
          <p v-else-if="activePage === 'Categories'">Organize your product collection</p>
          <p v-else>Store performance overview</p>
        </div>
        <div class="top-actions">
          <button class="icon-button" aria-label="Notifications">♧</button>
          <button v-if="activePage === 'Products'" class="primary-button" @click="openCreate"><span>＋</span> Add product</button>
        </div>
      </header>

      <section v-if="activePage === 'Products'" class="content">
        <div class="toolbar">
          <label class="search">
            <span>⌕</span>
            <input v-model="search" placeholder="Search products..." />
          </label>
          <button class="filter-button">Filter <span>⌄</span></button>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th class="check-col"><input type="checkbox" aria-label="Select all" /></th>
                <th>Product</th>
                <th>Category</th>
                <th>Price</th>
                <th>Inventory</th>
                <th>Status</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="product in filteredProducts" :key="product.id">
                <td><input type="checkbox" :aria-label="`Select ${product.name}`" /></td>
                <td>
                  <div class="product">
                    <div class="product-thumb" :style="{ background: product.color }">{{ product.icon }}</div>
                    <strong>{{ product.name }}</strong>
                  </div>
                </td>
                <td>{{ product.category }}</td>
                <td><strong>${{ product.price.toFixed(2) }}</strong></td>
                <td>{{ product.stock }} in stock</td>
                <td><span class="status" :class="product.status.toLowerCase().replaceAll(' ', '-')">{{ product.status }}</span></td>
                <td>
                  <div class="row-actions">
                    <button @click="openEdit(product)" title="Edit">✎</button>
                    <button class="delete" @click="deleteProduct(product.id)" title="Delete">⌫</button>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="table-footer">
          <span>Showing {{ filteredProducts.length }} of {{ products.length }} products</span>
          <div class="pagination"><button disabled>‹</button><button class="selected">1</button><button>2</button><button>›</button></div>
        </div>
      </section>

      <section v-else-if="activePage === 'Categories'" class="content">
        <div class="cards-grid">
          <article v-for="category in categories" :key="category.id" class="category-card">
            <div class="category-icon" :style="{ background: category.color }">{{ category.icon }}</div>
            <div><h3>{{ category.name }}</h3><p>{{ category.products }} products</p></div>
            <button class="card-menu">•••</button>
          </article>
        </div>
      </section>

      <section v-else-if="activePage === 'Orders'" class="content">
        <div class="table-wrap">
          <table>
            <thead><tr><th>Order</th><th>Customer</th><th>Date</th><th>Total</th><th>Status</th><th></th></tr></thead>
            <tbody>
              <tr v-for="order in orders" :key="order.id">
                <td><strong>{{ order.id }}</strong></td>
                <td><div class="customer"><div class="customer-avatar">{{ order.initials }}</div><strong>{{ order.customer }}</strong></div></td>
                <td>{{ order.date }}</td>
                <td><strong>${{ order.total.toFixed(2) }}</strong></td>
                <td><span class="status" :class="order.status.toLowerCase()">{{ order.status }}</span></td>
                <td><button class="more">•••</button></td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      <section v-else class="content dashboard">
        <article class="metric"><span>Revenue</span><strong>$24,580</strong><small>+12.5%</small></article>
        <article class="metric"><span>Orders</span><strong>1,284</strong><small>+8.2%</small></article>
        <article class="metric"><span>Customers</span><strong>892</strong><small>+4.7%</small></article>
      </section>
    </main>

    <div v-if="showModal" class="modal-backdrop" @click.self="showModal = false">
      <form class="modal" @submit.prevent="saveProduct">
        <div class="modal-header"><h2>{{ editingId ? 'Edit product' : 'Add product' }}</h2><button type="button" @click="showModal = false">×</button></div>
        <label>Product name<input v-model="form.name" required placeholder="Enter product name" /></label>
        <div class="form-row">
          <label>Category<select v-model="form.category"><option>Electronics</option><option>Fashion</option><option>Sports</option><option>Home & Living</option></select></label>
          <label>Status<select v-model="form.status"><option>Active</option><option>Draft</option><option>Out of stock</option></select></label>
        </div>
        <div class="form-row">
          <label>Price<input v-model="form.price" type="number" min="0" step="0.01" required placeholder="0.00" /></label>
          <label>Stock<input v-model="form.stock" type="number" min="0" required placeholder="0" /></label>
        </div>
        <div class="modal-actions"><button type="button" class="secondary-button" @click="showModal = false">Cancel</button><button type="submit" class="primary-button">Save product</button></div>
      </form>
    </div>
  </div>
</template>
