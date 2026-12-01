<script setup>
import { computed, nextTick, ref } from 'vue'

const activeSection = ref('Overview')
const sidebarOpen = ref(false)
const theme = ref(localStorage.getItem('papertrail-theme') === 'dark' ? 'dark' : 'light')
const searchQuery = ref('')
const orderFilter = ref('All orders')
const bookCategoryFilter = ref('All categories')
const addBookOpen = ref(false)
const notificationOpen = ref(false)
const toastMessage = ref('')
const printableOrder = ref(null)
const bookForm = ref({ title: '', author: '', category: 'Fiction', price: '', stock: '' })
const toastTimeout = ref()

const navigation = [
  { name: 'Overview', icon: 'grid' },
  { name: 'Books', icon: 'book', badge: '5' },
  { name: 'Orders', icon: 'bag', badge: '5' },
  { name: 'Customers', icon: 'users' },
  { name: 'Analytics', icon: 'chart' },
]

const orders = ref([
  { id: '#BK-1048', customer: 'Olivia Rhye', initials: 'OR', email: 'olivia.r@example.com', date: 'Today, 10:42 am', books: 'The Creative Act', total: 32.00, status: 'Processing', tone: 'amber' },
  { id: '#BK-1047', customer: 'Phoenix Baker', initials: 'PB', email: 'phoenix.b@example.com', date: 'Today, 9:18 am', books: 'Tomorrow, and Tomorrow, and Tomorrow', total: 28.50, status: 'Shipped', tone: 'blue' },
  { id: '#BK-1046', customer: 'Lana Steiner', initials: 'LS', email: 'lana.s@example.com', date: 'Yesterday', books: 'Crying in H Mart', total: 19.00, status: 'Delivered', tone: 'green' },
  { id: '#BK-1045', customer: 'Demi Wilkinson', initials: 'DW', email: 'demi.w@example.com', date: 'Yesterday', books: 'The Midnight Library', total: 24.00, status: 'Delivered', tone: 'green' },
  { id: '#BK-1044', customer: 'Candice Wu', initials: 'CW', email: 'candice.w@example.com', date: 'Oct 23, 2024', books: 'The Creative Act', total: 32.00, status: 'Cancelled', tone: 'red' },
])

const books = ref([
  { title: 'The Creative Act', author: 'Rick Rubin', category: 'Creativity', price: 32.00, stock: 48, sold: 186, cover: 'lavender', initials: 'CA' },
  { title: 'Tomorrow, and Tomorrow, and Tomorrow', author: 'Gabrielle Zevin', category: 'Fiction', price: 28.50, stock: 32, sold: 154, cover: 'peach', initials: 'T&T' },
  { title: 'Crying in H Mart', author: 'Michelle Zauner', category: 'Memoir', price: 19.00, stock: 7, sold: 128, cover: 'sage', initials: 'HM' },
  { title: 'The Midnight Library', author: 'Matt Haig', category: 'Fiction', price: 24.00, stock: 24, sold: 96, cover: 'blue', initials: 'ML' },
  { title: 'Everything I Know About Love', author: 'Dolly Alderton', category: 'Memoir', price: 21.00, stock: 0, sold: 82, cover: 'yellow', initials: 'LOVE' },
])

const customers = [
  { name: 'Olivia Rhye', email: 'olivia.r@example.com', initials: 'OR', orders: 18, spent: 462.50, joined: 'Mar 12, 2024' },
  { name: 'Phoenix Baker', email: 'phoenix.b@example.com', initials: 'PB', orders: 12, spent: 318.00, joined: 'Apr 08, 2024' },
  { name: 'Lana Steiner', email: 'lana.s@example.com', initials: 'LS', orders: 9, spent: 247.00, joined: 'Jun 21, 2024' },
  { name: 'Demi Wilkinson', email: 'demi.w@example.com', initials: 'DW', orders: 7, spent: 189.50, joined: 'Aug 02, 2024' },
  { name: 'Candice Wu', email: 'candice.w@example.com', initials: 'CW', orders: 6, spent: 156.00, joined: 'Sep 17, 2024' },
]

const chartData = [
  { day: 'Mon', value: 35 }, { day: 'Tue', value: 58 }, { day: 'Wed', value: 44 },
  { day: 'Thu', value: 74 }, { day: 'Fri', value: 53 }, { day: 'Sat', value: 91 },
  { day: 'Sun', value: 66 },
]

const formatCurrency = (value) => `$${Number(value).toFixed(2)}`
const normalizedSearch = computed(() => searchQuery.value.trim().toLowerCase())

const filteredOrders = computed(() => {
  const query = normalizedSearch.value
  return orders.value.filter((order) => {
    const matchesStatus = orderFilter.value === 'All orders' || order.status === orderFilter.value
    const matchesSearch = !query || [order.id, order.customer, order.email, order.books, order.status]
      .some((value) => value.toLowerCase().includes(query))
    return matchesStatus && matchesSearch
  })
})

const filteredBooks = computed(() => {
  const query = normalizedSearch.value
  return books.value.filter((book) =>
    (bookCategoryFilter.value === 'All categories' || book.category === bookCategoryFilter.value)
      && (!query || [book.title, book.author, book.category].some((value) => value.toLowerCase().includes(query))),
  )
})

const filteredCustomers = computed(() => {
  const query = normalizedSearch.value
  return customers.filter((customer) =>
    !query || [customer.name, customer.email].some((value) => value.toLowerCase().includes(query)),
  )
})

const pageTitle = computed(() => ({
  Overview: 'Overview',
  Books: 'Book inventory',
  Orders: 'Orders',
  Customers: 'Customers',
  Analytics: 'Analytics',
  Settings: 'Store settings',
}[activeSection.value] || 'Overview'))

const todayLabel = computed(() =>
  new Intl.DateTimeFormat('en-US', {
    weekday: 'long',
    month: 'long',
    day: 'numeric',
    year: 'numeric',
  }).format(new Date()),
)

const pageDescription = computed(() => ({
  Overview: 'Here’s what’s happening at your bookstore today.',
  Books: 'Manage your collection, stock levels, and pricing.',
  Orders: 'Keep track of every order from checkout to delivery.',
  Customers: 'Get to know the readers who keep coming back.',
  Analytics: 'A closer look at how your bookstore is performing.',
  Settings: 'Manage your store preferences and notifications.',
}[activeSection.value] || ''))

const pageCount = computed(() => {
  if (activeSection.value === 'Books') return filteredBooks.value.length
  if (activeSection.value === 'Customers') return filteredCustomers.value.length
  return filteredOrders.value.length
})

function navigateTo(section) {
  activeSection.value = section
  sidebarOpen.value = false
  searchQuery.value = ''
}

function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
  localStorage.setItem('papertrail-theme', theme.value)
}

function showToast(message) {
  toastMessage.value = message
  window.clearTimeout(toastTimeout.value)
  toastTimeout.value = window.setTimeout(() => {
    toastMessage.value = ''
  }, 3000)
}

function submitBook() {
  if (!bookForm.value.title.trim() || !bookForm.value.author.trim()) return

  const price = Number(bookForm.value.price)
  const stock = Number(bookForm.value.stock)
  if (!Number.isFinite(price) || price <= 0 || !Number.isInteger(stock) || stock < 0) {
    showToast('Enter a valid price and stock quantity.')
    return
  }

  books.value.unshift({
    title: bookForm.value.title.trim(),
    author: bookForm.value.author.trim(),
    category: bookForm.value.category,
    price,
    stock,
    sold: 0,
    cover: 'plum',
    initials: bookForm.value.title.trim().slice(0, 3).toUpperCase(),
  })
  bookForm.value = { title: '', author: '', category: 'Fiction', price: '', stock: '' }
  addBookOpen.value = false
  showToast('Book added to your inventory.')
}

function exportOrders() {
  const rows = [
    ['Order', 'Customer', 'Date', 'Book', 'Total', 'Status'],
    ...filteredOrders.value.map((order) => [
      order.id, order.customer, order.date, order.books, formatCurrency(order.total), order.status,
    ]),
  ]
  const csv = rows.map((row) => row.map((field) => `"${String(field).replaceAll('"', '""')}"`).join(',')).join('\n')
  const link = document.createElement('a')
  link.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8' }))
  link.download = 'papertrail-orders.csv'
  link.click()
  URL.revokeObjectURL(link.href)
  showToast('Your order report has been exported.')
}

async function printOrder(order) {
  printableOrder.value = order
  await nextTick()
  window.print()
}

function closeModal(event) {
  if (event.target === event.currentTarget) addBookOpen.value = false
}
</script>

<template>
  <div class="admin-shell" :data-theme="theme">
    <button v-if="sidebarOpen" class="sidebar-scrim" aria-label="Close navigation" @click="sidebarOpen = false"></button>

    <aside class="sidebar" :class="{ 'sidebar-open': sidebarOpen }">
      <a class="brand" href="#" aria-label="Papertrail home" @click.prevent="navigateTo('Overview')">
        <span class="brand-icon" aria-hidden="true">
          <svg viewBox="0 0 36 36" fill="none">
            <path d="M7.5 8.5c0-1.1.9-2 2-2h10.8c1.4 0 2.7.5 3.7 1.5l4.5 4.5c1 1 1.5 2.3 1.5 3.7V28c0 1.1-.9 2-2 2h-18c-1.4 0-2.5-1.1-2.5-2.5v-19Z" />
            <path d="M22 6.8V13c0 1.1.9 2 2 2h6M13 20h10M13 24h7" />
          </svg>
        </span>
        <span class="brand-label">papertrail<span>BOOKS & GOOD THINGS</span></span>
      </a>

      <div class="store-switcher">
        <span class="store-avatar">P</span>
        <span class="store-name">Papertrail Books<small>Online store</small></span>
        <svg class="switcher-chevron" viewBox="0 0 16 16" aria-hidden="true"><path d="m4 6 4 4 4-4" /></svg>
      </div>

      <p class="nav-label">WORKSPACE</p>
      <nav class="side-nav" aria-label="Admin navigation">
        <button
          v-for="item in navigation"
          :key="item.name"
          class="nav-item"
          :class="{ 'nav-item-active': activeSection === item.name }"
          type="button"
          @click="navigateTo(item.name)"
        >
          <svg v-if="item.icon === 'grid'" viewBox="0 0 20 20" aria-hidden="true"><rect x="3" y="3" width="5.5" height="5.5" rx="1" /><rect x="11.5" y="3" width="5.5" height="5.5" rx="1" /><rect x="3" y="11.5" width="5.5" height="5.5" rx="1" /><rect x="11.5" y="11.5" width="5.5" height="5.5" rx="1" /></svg>
          <svg v-else-if="item.icon === 'book'" viewBox="0 0 20 20" aria-hidden="true"><path d="M3.5 4.5A2 2 0 0 1 5.5 2.5H16v14H5.5a2 2 0 0 1-2-2v-10Z" /><path d="M3.5 14.5a2 2 0 0 1 2-2H16M7 6h5M7 9h6" /></svg>
          <svg v-else-if="item.icon === 'bag'" viewBox="0 0 20 20" aria-hidden="true"><path d="M4 6h12l1 11H3L4 6Z" /><path d="M7 7V5a3 3 0 0 1 6 0v2" /></svg>
          <svg v-else-if="item.icon === 'users'" viewBox="0 0 20 20" aria-hidden="true"><circle cx="7.5" cy="6.5" r="3" /><path d="M2.5 16v-1a5 5 0 0 1 10 0v1h-10ZM13 4a3 3 0 0 1 0 5.8M15 12a4 4 0 0 1 2.5 3.7v.3H15" /></svg>
          <svg v-else viewBox="0 0 20 20" aria-hidden="true"><path d="M3 16.5h14M4 13l4-4 3 2 5-6" /><path d="M12.5 5H16v3.5" /></svg>
          <span>{{ item.name }}</span>
          <span v-if="item.badge" class="nav-count">{{ item.badge }}</span>
        </button>
      </nav>

      <p class="nav-label tools-label">PREFERENCES</p>
      <button class="nav-item settings-link" :class="{ 'nav-item-active': activeSection === 'Settings' }" type="button" @click="navigateTo('Settings')">
        <svg viewBox="0 0 20 20" aria-hidden="true"><circle cx="10" cy="10" r="3" /><path d="m16.1 12.5 1 .8-1.5 2.6-1.3-.5a6.8 6.8 0 0 1-1.6.9l-.2 1.4h-3l-.2-1.4a6.8 6.8 0 0 1-1.6-.9l-1.3.5-1.5-2.6 1-.8a6.4 6.4 0 0 1 0-1.9l-1-.8 1.5-2.6 1.3.5a6.8 6.8 0 0 1 1.6-.9l.2-1.4h3l.2 1.4a6.8 6.8 0 0 1 1.6.9l1.3-.5 1.5 2.6-1 .8a6.4 6.4 0 0 1 0 1.9Z" /></svg>
        <span>Settings</span>
      </button>

      <div class="sidebar-bottom">
        <div class="help-card">
          <span class="help-icon">✳</span>
          <div><strong>Need a hand?</strong><span>Our team is here to help.</span></div>
          <button type="button" aria-label="Contact support" @click="showToast('Support: hello@papertrailbooks.com')">↗</button>
        </div>
        <button class="profile-button" type="button" @click="showToast('Signed in as Alex Morgan')">
          <span class="profile-avatar">AM</span>
          <span class="profile-text"><strong>Alex Morgan</strong><small>Store owner</small></span>
          <span class="profile-more">···</span>
        </button>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <button class="mobile-menu" type="button" aria-label="Open navigation" @click="sidebarOpen = true">
          <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M3 5h14M3 10h14M3 15h14" /></svg>
        </button>
        <div class="breadcrumbs"><span>Store</span><span class="breadcrumb-slash">/</span><strong>{{ pageTitle }}</strong></div>
        <div class="topbar-actions">
          <label class="global-search">
            <svg viewBox="0 0 20 20" aria-hidden="true"><circle cx="8.7" cy="8.7" r="5.7" /><path d="m13 13 4 4" /></svg>
            <input v-model="searchQuery" type="search" :placeholder="activeSection === 'Overview' ? 'Search anything...' : `Search ${activeSection.toLowerCase()}...`" />
            <kbd>⌘ K</kbd>
          </label>
          <button
            class="icon-button theme-button"
            type="button"
            :aria-label="theme === 'light' ? 'Switch to dark mode' : 'Switch to light mode'"
            :title="theme === 'light' ? 'Switch to dark mode' : 'Switch to light mode'"
            @click="toggleTheme"
          >
            <svg v-if="theme === 'light'" viewBox="0 0 20 20" aria-hidden="true">
              <path d="M16.5 12.8A7 7 0 0 1 7.2 3.5a7 7 0 1 0 9.3 9.3Z" />
            </svg>
            <svg v-else viewBox="0 0 20 20" aria-hidden="true">
              <circle cx="10" cy="10" r="3.3" />
              <path d="M10 2v1.5M10 16.5V18M18 10h-1.5M3.5 10H2m13.7-5.7-1.1 1.1M5.4 14.6l-1.1 1.1m11.4 0-1.1-1.1M5.4 5.4 4.3 4.3" />
            </svg>
          </button>
          <button class="icon-button notification-button" type="button" aria-label="Notifications" @click="notificationOpen = !notificationOpen">
            <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M15.5 8a5.5 5.5 0 0 0-11 0c0 6-2 6-2 7.5h15C17.5 14 15.5 14 15.5 8ZM8 18h4" /></svg>
            <span class="notification-dot"></span>
          </button>
          <div v-if="notificationOpen" class="notification-popover">
            <strong>You’re all caught up</strong>
            <span>We’ll let you know when something new comes in.</span>
          </div>
          <span class="topbar-divider"></span>
          <button class="help-button" type="button" @click="showToast('Support: hello@papertrailbooks.com')">
            <svg viewBox="0 0 20 20" aria-hidden="true"><circle cx="10" cy="10" r="7" /><path d="M8 7.5a2.1 2.1 0 1 1 3.2 1.8c-.8.5-1.2.9-1.2 1.9M10 14h.01" /></svg>
            <span>Help</span>
          </button>
        </div>
      </header>

      <div class="page-wrap">
        <section class="page-heading">
          <div>
            <p class="eyebrow"><span class="status-pulse"></span> {{ todayLabel }}</p>
            <h1>{{ activeSection === 'Overview' ? 'Good morning, Alex' : pageTitle }}<span v-if="activeSection === 'Overview'"> ☀</span></h1>
            <p class="page-subtitle">{{ pageDescription }}</p>
          </div>
          <div class="heading-actions">
            <button v-if="activeSection === 'Books'" class="button button-outline" type="button" @click="exportOrders">
              <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M10 3v9m0 0 3-3m-3 3L7 9M4 13v3h12v-3" /></svg>
              Export
            </button>
            <button v-if="activeSection === 'Orders'" class="button button-outline" type="button" @click="exportOrders">
              <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M10 3v9m0 0 3-3m-3 3L7 9M4 13v3h12v-3" /></svg>
              Export
            </button>
            <button v-if="activeSection === 'Books' || activeSection === 'Overview'" class="button button-primary" type="button" @click="addBookOpen = true">
              <span class="plus">+</span> Add a book
            </button>
            <button v-if="activeSection === 'Orders'" class="button button-primary" type="button" @click="showToast('New orders appear here as soon as they come in.')">
              <span class="plus">+</span> Create order
            </button>
            <button v-if="activeSection === 'Customers'" class="button button-primary" type="button" @click="showToast('Customer invitations are coming soon.')">
              <span class="plus">+</span> Invite customer
            </button>
            <button v-if="activeSection === 'Analytics'" class="button button-outline" type="button" @click="showToast('Date range: last 7 days')">
              Last 7 days <span aria-hidden="true">⌄</span>
            </button>
            <button v-if="activeSection === 'Settings'" class="button button-primary" type="button" @click="showToast('Your store settings are up to date.')">Save changes</button>
          </div>
        </section>

        <template v-if="activeSection === 'Overview' || activeSection === 'Analytics'">
          <section class="stat-grid" aria-label="Store performance">
            <article class="stat-card">
              <div class="stat-top"><span>Total sales</span><span class="stat-icon stat-icon-violet"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M10 2.5v15M14 5.5H8a2.5 2.5 0 0 0 0 5h4a2.5 2.5 0 0 1 0 5H5" /></svg></span></div>
              <strong class="stat-number">$12,486<span>.00</span></strong>
              <div class="stat-foot"><span class="trend-positive">↗ 12.8%</span><span>vs. last month</span></div>
              <div class="stat-sparkline spark-purple"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
            </article>
            <article class="stat-card">
              <div class="stat-top"><span>Orders</span><span class="stat-icon stat-icon-peach"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 6h12l1 11H3L4 6ZM7 7V5a3 3 0 0 1 6 0v2" /></svg></span></div>
              <strong class="stat-number">384</strong>
              <div class="stat-foot"><span class="trend-positive">↗ 8.2%</span><span>vs. last month</span></div>
              <div class="stat-sparkline spark-orange"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
            </article>
            <article class="stat-card">
              <div class="stat-top"><span>Customers</span><span class="stat-icon stat-icon-green"><svg viewBox="0 0 20 20" aria-hidden="true"><circle cx="8" cy="6.5" r="3" /><path d="M2.5 17v-1a5.5 5.5 0 0 1 11 0v1H2.5ZM14 4a3 3 0 0 1 0 5.8M15 12a4 4 0 0 1 2.5 3.7v.3H15" /></svg></span></div>
              <strong class="stat-number">1,249</strong>
              <div class="stat-foot"><span class="trend-positive">↗ 5.4%</span><span>vs. last month</span></div>
              <div class="stat-sparkline spark-green"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
            </article>
            <article class="stat-card">
              <div class="stat-top"><span>Avg. order value</span><span class="stat-icon stat-icon-blue"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M3 15.5h14M4 12l4-4 3 2 5-6" /><path d="M12.5 4H16v3.5" /></svg></span></div>
              <strong class="stat-number">$32<span>.52</span></strong>
              <div class="stat-foot"><span class="trend-negative">↘ 2.1%</span><span>vs. last month</span></div>
              <div class="stat-sparkline spark-blue"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
            </article>
          </section>

          <section class="dashboard-grid">
            <article class="panel sales-panel">
              <div class="panel-header">
                <div><h2>Sales overview</h2><p>Keep an eye on how things are going.</p></div>
                <button class="select-button" type="button" @click="showToast('Showing sales from the last 7 days.')">Last 7 days <span>⌄</span></button>
              </div>
              <div class="chart-summary"><strong>$4,284.00</strong><span class="trend-positive">↗ 12.8%</span><small>compared to last week</small></div>
              <div class="chart-area">
                <div class="chart-y-labels"><span>$1,500</span><span>$1,000</span><span>$500</span><span>$0</span></div>
                <div class="chart">
                  <div class="chart-gridlines"><i></i><i></i><i></i><i></i></div>
                  <div class="chart-bars">
                    <div v-for="(bar, index) in chartData" :key="bar.day" class="chart-column">
                      <span v-if="index === 5" class="chart-tooltip">$1,284</span>
                      <i :class="{ 'chart-bar-highlight': index === 5 }" :style="{ height: `${bar.value}%` }"></i>
                      <span>{{ bar.day }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </article>

            <article class="panel top-books-panel">
              <div class="panel-header">
                <div><h2>Top books</h2><p>Your readers’ current favorites.</p></div>
                <button class="more-button" type="button" aria-label="More top books options" @click="navigateTo('Books')">•••</button>
              </div>
              <div class="top-book-list">
                <div v-for="(book, index) in books.slice(0, 4)" :key="book.title" class="top-book">
                  <span class="rank">{{ String(index + 1).padStart(2, '0') }}</span>
                  <span class="mini-cover" :class="`cover-${book.cover}`">{{ book.initials }}</span>
                  <span class="top-book-info"><strong>{{ book.title }}</strong><small>{{ book.author }}</small></span>
                  <span class="top-book-sold">{{ book.sold }}<small>sold</small></span>
                </div>
              </div>
              <button class="view-all-link" type="button" @click="navigateTo('Books')">View all books <span>→</span></button>
            </article>
          </section>

          <section class="panel orders-panel">
            <div class="panel-header orders-panel-header">
              <div><h2>Recent orders</h2><p>A little update from your bookshop.</p></div>
              <button class="view-all-button" type="button" @click="navigateTo('Orders')">View all orders <span>→</span></button>
            </div>
            <div class="table-scroll">
              <table class="data-table">
                <thead><tr><th>ORDER</th><th>CUSTOMER</th><th>BOOK</th><th>DATE</th><th>AMOUNT</th><th>STATUS</th><th></th></tr></thead>
                <tbody>
                  <tr v-for="order in orders.slice(0, 4)" :key="order.id">
                    <td class="order-id">{{ order.id }}</td>
                    <td><div class="customer-cell"><span class="customer-avatar" :class="`avatar-${order.tone}`">{{ order.initials }}</span><span><strong>{{ order.customer }}</strong><small>{{ order.email }}</small></span></div></td>
                    <td class="book-cell">{{ order.books }}</td>
                    <td class="date-cell">{{ order.date }}</td>
                    <td class="amount-cell">{{ formatCurrency(order.total) }}</td>
                    <td><span class="status-pill" :class="`status-${order.tone}`"><i></i>{{ order.status }}</span></td>
                    <td><button class="row-print" type="button" :aria-label="`Print report for order ${order.id}`" @click="printOrder(order)">Print</button></td>
                  </tr>
                </tbody>
              </table>
            </div>
          </section>
          <footer class="content-footer"><span>Showing live store data</span><span>Need a break? Your books have got this. <span aria-hidden="true">✦</span></span></footer>
        </template>

        <section v-else-if="activeSection === 'Books'" class="panel full-panel">
          <div class="panel-header list-panel-header">
            <div><h2>Your collection <span class="subtle-count">{{ books.length }} books</span></h2><p>Everything on your shelves, all in one place.</p></div>
            <label class="filter-select"><span class="sr-only">Filter books by category</span><select v-model="bookCategoryFilter"><option>All categories</option><option>Fiction</option><option>Memoir</option><option>Creativity</option><option>Nonfiction</option><option>Poetry</option></select></label>
          </div>
          <div class="table-scroll">
            <table class="data-table books-table">
              <thead><tr><th>BOOK</th><th>CATEGORY</th><th>PRICE</th><th>IN STOCK</th><th>SOLD</th><th>STATUS</th><th></th></tr></thead>
              <tbody>
                <tr v-for="book in filteredBooks" :key="`${book.title}-${book.author}`">
                  <td><div class="book-product"><span class="mini-cover book-cover" :class="`cover-${book.cover}`">{{ book.initials }}</span><span><strong>{{ book.title }}</strong><small>{{ book.author }}</small></span></div></td>
                  <td><span class="category-pill">{{ book.category }}</span></td>
                  <td class="amount-cell">{{ formatCurrency(book.price) }}</td>
                  <td><span :class="{ 'stock-low': book.stock < 10 }">{{ book.stock }} copies</span></td>
                  <td>{{ book.sold }}</td>
                  <td><span class="status-pill" :class="book.stock === 0 ? 'status-red' : book.stock < 10 ? 'status-amber' : 'status-green'"><i></i>{{ book.stock === 0 ? 'Out of stock' : book.stock < 10 ? 'Low stock' : 'In stock' }}</span></td>
                  <td><button class="row-more" type="button" :aria-label="`Edit ${book.title}`" @click="showToast(`${book.title} selected for editing.`)">···</button></td>
                </tr>
                <tr v-if="filteredBooks.length === 0"><td colspan="7" class="empty-state">No books found. Try another search.</td></tr>
              </tbody>
            </table>
          </div>
          <div class="list-footer"><span>Showing {{ pageCount }} of {{ books.length }} books</span><div><button disabled type="button">← Previous</button><button type="button" @click="showToast('You’re viewing the full collection.')">Next →</button></div></div>
        </section>

        <section v-else-if="activeSection === 'Orders'" class="panel full-panel">
          <div class="panel-header list-panel-header">
            <div><h2>All orders <span class="subtle-count">{{ filteredOrders.length }} orders</span></h2><p>From your customers’ carts to their doorsteps.</p></div>
            <label class="filter-select"><span class="sr-only">Filter orders by status</span><select v-model="orderFilter"><option>All orders</option><option>Processing</option><option>Shipped</option><option>Delivered</option><option>Cancelled</option></select></label>
          </div>
          <div class="table-scroll">
            <table class="data-table">
              <thead><tr><th>ORDER</th><th>CUSTOMER</th><th>BOOK</th><th>DATE</th><th>AMOUNT</th><th>STATUS</th><th></th></tr></thead>
              <tbody>
                <tr v-for="order in filteredOrders" :key="order.id">
                  <td class="order-id">{{ order.id }}</td>
                  <td><div class="customer-cell"><span class="customer-avatar" :class="`avatar-${order.tone}`">{{ order.initials }}</span><span><strong>{{ order.customer }}</strong><small>{{ order.email }}</small></span></div></td>
                  <td class="book-cell">{{ order.books }}</td><td class="date-cell">{{ order.date }}</td><td class="amount-cell">{{ formatCurrency(order.total) }}</td>
                  <td><span class="status-pill" :class="`status-${order.tone}`"><i></i>{{ order.status }}</span></td>
                  <td><button class="row-print" type="button" :aria-label="`Print report for order ${order.id}`" @click="printOrder(order)">Print</button></td>
                </tr>
                <tr v-if="filteredOrders.length === 0"><td colspan="7" class="empty-state">No orders found. Try changing your search or filter.</td></tr>
              </tbody>
            </table>
          </div>
          <div class="list-footer"><span>Showing {{ pageCount }} of {{ orders.length }} orders</span><div><button disabled type="button">← Previous</button><button type="button" @click="showToast('You’re viewing the latest orders.')">Next →</button></div></div>
        </section>

        <section v-else-if="activeSection === 'Customers'" class="panel full-panel">
          <div class="panel-header list-panel-header"><div><h2>Your readers <span class="subtle-count">{{ filteredCustomers.length }} customers</span></h2><p>Good books make for good company.</p></div></div>
          <div class="table-scroll">
            <table class="data-table">
              <thead><tr><th>CUSTOMER</th><th>ORDERS</th><th>TOTAL SPENT</th><th>FIRST SEEN</th><th>PROFILE</th></tr></thead>
              <tbody>
                <tr v-for="customer in filteredCustomers" :key="customer.email">
                  <td><div class="customer-cell"><span class="customer-avatar avatar-violet">{{ customer.initials }}</span><span><strong>{{ customer.name }}</strong><small>{{ customer.email }}</small></span></div></td>
                  <td>{{ customer.orders }}</td><td class="amount-cell">{{ formatCurrency(customer.spent) }}</td><td class="date-cell">{{ customer.joined }}</td>
                  <td><button class="profile-link" type="button" @click="showToast(`${customer.name} has placed ${customer.orders} orders.`)">View profile →</button></td>
                </tr>
                <tr v-if="filteredCustomers.length === 0"><td colspan="5" class="empty-state">No readers found. Try another search.</td></tr>
              </tbody>
            </table>
          </div>
          <div class="list-footer"><span>Showing {{ pageCount }} of {{ customers.length }} readers</span><div><button disabled type="button">← Previous</button><button type="button" @click="showToast('You’re viewing all your readers.')">Next →</button></div></div>
        </section>

        <section v-else-if="activeSection === 'Settings'" class="settings-grid">
          <article class="panel settings-panel">
            <div class="panel-header"><div><h2>Store profile</h2><p>Make it feel like yours.</p></div></div>
            <label class="settings-field">Store name<input value="Papertrail Books" type="text" /></label>
            <label class="settings-field">Store email<input value="hello@papertrailbooks.com" type="email" /></label>
            <label class="settings-field">Currency<select><option>USD — US Dollar</option><option>EUR — Euro</option><option>GBP — British Pound</option></select></label>
            <label class="settings-field">Store description<textarea rows="3">Independent books for curious minds.</textarea></label>
          </article>
          <article class="panel settings-panel">
            <div class="panel-header"><div><h2>Notifications</h2><p>Choose the notes you’d like to receive.</p></div></div>
            <label class="toggle-setting"><span><strong>New order alerts</strong><small>Get a note when someone places an order.</small></span><input type="checkbox" checked /><i></i></label>
            <label class="toggle-setting"><span><strong>Low stock reminders</strong><small>Know when a favorite is nearly sold out.</small></span><input type="checkbox" checked /><i></i></label>
            <label class="toggle-setting"><span><strong>Weekly store digest</strong><small>A little roundup of your week in books.</small></span><input type="checkbox" /><i></i></label>
          </article>
        </section>
      </div>
    </main>

    <Transition name="toast">
      <div v-if="toastMessage" class="toast-message" role="status"><span>✓</span>{{ toastMessage }}</div>
    </Transition>

    <Transition name="modal">
      <div v-if="addBookOpen" class="modal-backdrop" @click="closeModal">
        <section class="book-modal" role="dialog" aria-modal="true" aria-labelledby="book-modal-title">
          <button class="modal-close" type="button" aria-label="Close dialog" @click="addBookOpen = false">×</button>
          <span class="modal-book-icon">＋</span>
          <h2 id="book-modal-title">A new chapter</h2>
          <p>Add a title to your collection. There’s always room for one more.</p>
          <form class="book-form" @submit.prevent="submitBook">
            <label>Book title<input v-model="bookForm.title" type="text" placeholder="e.g. The Book of Delights" required /></label>
            <label>Author<input v-model="bookForm.author" type="text" placeholder="Who wrote it?" required /></label>
            <div class="form-pair">
              <label>Category<select v-model="bookForm.category"><option>Fiction</option><option>Memoir</option><option>Creativity</option><option>Nonfiction</option><option>Poetry</option></select></label>
              <label>Price ($)<input v-model="bookForm.price" type="number" min="0.01" step="0.01" placeholder="24.00" required /></label>
            </div>
            <label>Copies in stock<input v-model="bookForm.stock" type="number" min="0" step="1" placeholder="25" required /></label>
            <div class="form-actions"><button class="button button-outline" type="button" @click="addBookOpen = false">Maybe later</button><button class="button button-primary" type="submit">Add to collection <span>→</span></button></div>
          </form>
        </section>
      </div>
    </Transition>

    <section v-if="printableOrder" class="print-receipt" aria-label="Order report">
      <header>
        <p class="print-store-name">Papertrail Books</p>
        <h1>Order report</h1>
      </header>
      <dl class="print-order-details">
        <div><dt>Order</dt><dd>{{ printableOrder.id }}</dd></div>
        <div><dt>Date</dt><dd>{{ printableOrder.date }}</dd></div>
        <div><dt>Status</dt><dd>{{ printableOrder.status }}</dd></div>
      </dl>
      <section class="print-customer">
        <h2>Customer</h2>
        <p>{{ printableOrder.customer }}</p>
        <p>{{ printableOrder.email }}</p>
      </section>
      <table>
        <thead><tr><th>Book</th><th>Total</th></tr></thead>
        <tbody><tr><td>{{ printableOrder.books }}</td><td>{{ formatCurrency(printableOrder.total) }}</td></tr></tbody>
        <tfoot><tr><th>Order total</th><th>{{ formatCurrency(printableOrder.total) }}</th></tr></tfoot>
      </table>
      <p class="print-thank-you">Thank you for shopping with us.</p>
    </section>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=DM+Serif+Display:ital@0;1&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #24252b;
  background: #f7f8fa;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  --ink: #24252b;
  --muted: #898b96;
  --line: #ececf0;
  --accent: #c76b52;
  --sidebar: #242630;
}
* { box-sizing: border-box; }
body { margin: 0; min-width: 0; min-height: 100vh; background: #f7f8fa; }
button, input, select, textarea { font: inherit; }
button, a { -webkit-tap-highlight-color: transparent; }
button { color: inherit; }
button:focus-visible, a:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible { outline: 3px solid rgba(199,107,82,.35); outline-offset: 2px; }
.admin-shell { min-height: 100vh; }
.sidebar { position: fixed; z-index: 12; inset: 0 auto 0 0; display: flex; flex-direction: column; width: 248px; padding: 27px 15px 16px; color: #b6b7c1; background: var(--sidebar); }
.brand { display: flex; align-items: center; gap: 11px; padding: 0 8px; color: #fff; text-decoration: none; }
.brand-icon { display: grid; width: 37px; height: 37px; place-items: center; color: #edb19d; background: rgba(235,171,150,.13); border: 1px solid rgba(235,171,150,.2); border-radius: 12px; }
.brand-icon svg { width: 25px; height: 25px; stroke: currentColor; stroke-width: 1.4; stroke-linecap: round; stroke-linejoin: round; }
.brand-label { font-family: 'DM Serif Display', Georgia, serif; font-size: 19px; line-height: 1; letter-spacing: .01em; }
.brand-label > span { display: block; margin-top: 6px; color: #a4a5b1; font-family: 'DM Sans', sans-serif; font-size: 7px; font-weight: 600; letter-spacing: .19em; }
.store-switcher { display: flex; align-items: center; gap: 10px; height: 59px; margin: 30px 0 29px; padding: 0 10px; border: 1px solid #3b3d48; border-radius: 8px; background: #2b2d37; }
.store-avatar { display: grid; width: 29px; height: 29px; place-items: center; flex: 0 0 auto; color: #f5dccf; background: #855b4f; border-radius: 7px; font-family: 'DM Serif Display', Georgia, serif; font-size: 18px; }
.store-name { color: #f2f2f4; font-size: 10px; font-weight: 500; line-height: 1.4; }
.store-name small { display: block; color: #9c9eaa; font-size: 9px; font-weight: 400; }
.switcher-chevron { width: 14px; height: 14px; margin-left: auto; fill: none; stroke: #8c8e9b; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.nav-label { margin: 0 0 10px 11px; color: #777a88; font-size: 8px; font-weight: 600; letter-spacing: .16em; }
.side-nav { display: grid; gap: 4px; }
.nav-item { width: 100%; height: 42px; display: flex; align-items: center; gap: 12px; padding: 0 12px; border: 0; border-radius: 6px; background: transparent; color: #b0b1bc; text-align: left; cursor: pointer; font-size: 11px; transition: background .16s, color .16s; }
.nav-item:hover { color: #fff; background: #2d2f3a; }
.nav-item-active, .nav-item-active:hover { color: #fff; background: #41404a; box-shadow: inset 2px 0 #e7a38c; }
.nav-item svg { width: 17px; height: 17px; flex: 0 0 auto; fill: none; stroke: currentColor; stroke-width: 1.35; stroke-linecap: round; stroke-linejoin: round; }
.nav-count { margin-left: auto; color: #a6a7b3; font-size: 9px; }
.tools-label { margin-top: 33px; }
.settings-link { flex: 0 0 auto; }
.sidebar-bottom { margin-top: auto; }
.help-card { position: relative; display: flex; align-items: center; gap: 9px; margin: 0 0 17px; padding: 12px 10px; border: 1px solid #393b46; border-radius: 7px; background: #2b2d37; }
.help-icon { display: grid; width: 25px; height: 25px; flex: 0 0 auto; place-items: center; color: #ecb09a; background: #423b40; border-radius: 7px; font-size: 12px; }
.help-card > div { display: grid; gap: 4px; }
.help-card strong { color: #e7e7ea; font-size: 9px; font-weight: 500; }
.help-card > div > span { color: #9b9da8; font-size: 8px; }
.help-card button { margin-left: auto; padding: 3px; border: 0; background: none; color: #9c9eaa; cursor: pointer; }
.profile-button { display: flex; width: 100%; align-items: center; gap: 10px; padding: 13px 3px 1px; border: 0; border-top: 1px solid #3a3b46; background: transparent; color: #fff; text-align: left; cursor: pointer; }
.profile-avatar { display: grid; width: 30px; height: 30px; place-items: center; border-radius: 50%; color: #694c47; background: #ecc8ba; font-size: 9px; font-weight: 600; }
.profile-text { display: grid; gap: 3px; }
.profile-text strong { font-size: 9px; font-weight: 500; }
.profile-text small { color: #9b9da8; font-size: 8px; }
.profile-more { margin-left: auto; color: #a9aab5; font-size: 17px; letter-spacing: 1px; }
.main-content { min-height: 100vh; margin-left: 248px; }
.topbar { position: sticky; z-index: 5; top: 0; display: flex; height: 65px; align-items: center; justify-content: space-between; padding: 0 4.2%; border-bottom: 1px solid #ececf0; background: rgba(255,255,255,.94); backdrop-filter: blur(12px); }
.breadcrumbs { display: flex; align-items: center; gap: 11px; color: #92939c; font-size: 10px; }
.breadcrumbs strong { color: #3a3b43; font-weight: 500; }
.breadcrumb-slash { color: #c6c7cf; }
.topbar-actions { position: relative; display: flex; height: 100%; align-items: center; gap: 18px; }
.global-search { display: flex; width: 241px; height: 34px; align-items: center; gap: 8px; padding: 0 9px; border: 1px solid #e8e8ed; border-radius: 5px; background: #fbfbfc; }
.global-search svg { width: 15px; height: 15px; flex: 0 0 auto; fill: none; stroke: #9698a3; stroke-width: 1.5; stroke-linecap: round; }
.global-search input { width: 100%; min-width: 0; padding: 0; border: 0; outline: 0; color: #34353d; background: transparent; font-size: 9px; }
.global-search input::placeholder { color: #9b9ca5; }
.global-search kbd { flex: 0 0 auto; padding: 3px 4px; border: 1px solid #ebebef; border-radius: 3px; color: #a2a3ac; background: #fff; font: 8px 'DM Sans', sans-serif; }
.icon-button, .help-button { display: flex; align-items: center; justify-content: center; position: relative; padding: 0; border: 0; background: none; cursor: pointer; }
.icon-button svg, .help-button svg { width: 17px; height: 17px; fill: none; stroke: #777985; stroke-width: 1.35; stroke-linecap: round; stroke-linejoin: round; }
.notification-dot { position: absolute; top: -1px; right: 0; width: 5px; height: 5px; border: 1px solid #fff; border-radius: 50%; background: #d9876c; }
.notification-popover { position: absolute; z-index: 10; top: 54px; right: 42px; display: grid; width: 225px; gap: 7px; padding: 15px; border: 1px solid var(--line); border-radius: 8px; background: #fff; box-shadow: 0 12px 35px rgba(32,34,41,.12); }
.notification-popover strong { font-size: 10px; }
.notification-popover span { color: var(--muted); font-size: 9px; line-height: 1.5; }
.topbar-divider { width: 1px; height: 22px; background: #e9e9ee; }
.help-button { gap: 6px; color: #696b75; font-size: 9px; }
.help-button svg { width: 16px; height: 16px; }
.mobile-menu { display: none; }
.page-wrap { max-width: 1570px; margin: 0 auto; padding: 35px 4.2% 20px; }
.page-heading { display: flex; align-items: flex-end; justify-content: space-between; gap: 20px; margin: 0 0 25px; }
.eyebrow { display: flex; align-items: center; gap: 7px; margin: 0 0 11px; color: #898b95; font-size: 9px; }
.status-pulse { width: 6px; height: 6px; border-radius: 50%; background: #80ae90; box-shadow: 0 0 0 3px #e6f1e9; }
.page-heading h1 { margin: 0; color: #25262d; font-size: 23px; font-weight: 600; letter-spacing: -.045em; }
.page-heading h1 > span { font-size: 19px; }
.page-subtitle { margin: 7px 0 0; color: #898b95; font-size: 10px; }
.heading-actions { display: flex; align-items: center; gap: 8px; }
.button { height: 35px; display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 0 12px; border: 1px solid transparent; border-radius: 5px; cursor: pointer; font-size: 9px; font-weight: 500; white-space: nowrap; transition: background .15s, border-color .15s, transform .15s; }
.button:hover { transform: translateY(-1px); }
.button svg { width: 14px; height: 14px; fill: none; stroke: currentColor; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.button-outline { border-color: #e5e5ea; color: #555762; background: #fff; }
.button-outline:hover { border-color: #c9c9d1; background: #fafafb; }
.button-primary { border-color: #c76b52; color: #fff; background: #c76b52; box-shadow: 0 2px 4px rgba(174,89,67,.12); }
.button-primary:hover { border-color: #b75d46; background: #b75d46; }
.plus { font-size: 15px; font-weight: 400; line-height: 1; }
.stat-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 13px; }
.stat-card { position: relative; min-width: 0; height: 131px; overflow: hidden; padding: 15px 15px 12px; border: 1px solid #ededf1; border-radius: 8px; background: #fff; box-shadow: 0 1px 2px rgba(31,35,45,.02); }
.stat-top { display: flex; align-items: center; justify-content: space-between; color: #737580; font-size: 9px; }
.stat-icon { display: grid; width: 29px; height: 29px; place-items: center; border-radius: 8px; }
.stat-icon svg { width: 16px; height: 16px; fill: none; stroke: currentColor; stroke-width: 1.35; stroke-linecap: round; stroke-linejoin: round; }
.stat-icon-violet { color: #8c77bf; background: #f0ecf9; }
.stat-icon-peach { color: #c6795f; background: #fcf0ea; }
.stat-icon-green { color: #5d9875; background: #eaf4ed; }
.stat-icon-blue { color: #6288ad; background: #eaf1f8; }
.stat-number { display: block; margin-top: 10px; color: #25262d; font-size: 23px; font-weight: 600; letter-spacing: -.055em; line-height: 1; }
.stat-number span { font-size: 15px; font-weight: 500; }
.stat-foot { position: relative; z-index: 1; display: flex; align-items: center; gap: 6px; margin-top: 9px; color: #9899a1; font-size: 8px; }
.trend-positive, .trend-negative { font-size: 8px; font-weight: 600; }
.trend-positive { color: #4a9a69; }
.trend-negative { color: #c66b60; }
.stat-sparkline { position: absolute; right: 13px; bottom: 13px; display: flex; width: 69px; height: 29px; align-items: end; gap: 3px; opacity: .63; }
.stat-sparkline i { flex: 1; border-radius: 2px 2px 0 0; background: currentColor; }
.stat-sparkline i:nth-child(1) { height: 34%; }.stat-sparkline i:nth-child(2) { height: 53%; }.stat-sparkline i:nth-child(3) { height: 42%; }.stat-sparkline i:nth-child(4) { height: 68%; }.stat-sparkline i:nth-child(5) { height: 55%; }.stat-sparkline i:nth-child(6) { height: 77%; }.stat-sparkline i:nth-child(7) { height: 63%; }.stat-sparkline i:nth-child(8) { height: 87%; }.stat-sparkline i:nth-child(9) { height: 72%; }.stat-sparkline i:nth-child(10) { height: 100%; }.stat-sparkline i:nth-child(11) { height: 83%; }.stat-sparkline i:nth-child(12) { height: 96%; }
.spark-purple { color: #c2b5df; }.spark-orange { color: #e4b19a; }.spark-green { color: #9ac4a8; }.spark-blue { color: #a6bfda; }
.dashboard-grid { display: grid; grid-template-columns: minmax(0, 1.55fr) minmax(275px, .95fr); gap: 13px; margin-top: 14px; }
.panel { min-width: 0; border: 1px solid #ededf1; border-radius: 8px; background: #fff; box-shadow: 0 1px 2px rgba(31,35,45,.02); }
.sales-panel, .top-books-panel { height: 276px; padding: 16px; }
.panel-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 12px; }
.panel-header h2 { margin: 0; color: #33343b; font-size: 11px; font-weight: 600; letter-spacing: -.01em; }
.panel-header p { margin: 5px 0 0; color: #999aa3; font-size: 8px; }
.select-button { display: flex; align-items: center; gap: 12px; height: 27px; padding: 0 8px; border: 1px solid #e9e9ed; border-radius: 4px; color: #6a6b75; background: #fff; font-size: 8px; cursor: pointer; }
.select-button span { color: #9a9ba3; }
.chart-summary { display: flex; align-items: baseline; gap: 8px; margin: 14px 0 3px; }
.chart-summary > strong { color: #282930; font-size: 18px; letter-spacing: -.04em; }
.chart-summary small { color: #a1a1a8; font-size: 8px; }
.chart-area { display: grid; grid-template-columns: 35px 1fr; height: 143px; padding-top: 6px; }
.chart-y-labels { display: flex; flex-direction: column; justify-content: space-between; padding: 0 0 18px; color: #a0a1a8; font-size: 7px; }
.chart { position: relative; height: 100%; }
.chart-gridlines { position: absolute; inset: 0 0 18px; display: flex; flex-direction: column; justify-content: space-between; }
.chart-gridlines i { width: 100%; height: 1px; border-top: 1px dashed #ededef; }
.chart-bars { position: absolute; inset: 0; display: grid; grid-template-columns: repeat(7, 1fr); align-items: end; gap: 9px; }
.chart-column { position: relative; display: flex; height: 100%; flex-direction: column; align-items: center; justify-content: flex-end; gap: 7px; color: #a0a1a8; font-size: 8px; }
.chart-column > i { z-index: 1; width: min(25px, 65%); min-height: 9px; border-radius: 3px 3px 0 0; background: #eeeaf5; transition: background .2s; }
.chart-column > i:hover { background: #c6b7dd; }
.chart-column > i.chart-bar-highlight { background: #c77b63; }
.chart-tooltip { position: absolute; z-index: 2; bottom: calc(91% + 24px); left: 50%; padding: 5px 6px; transform: translateX(-50%); border-radius: 3px; color: white; background: #30313a; font-size: 7px; white-space: nowrap; }
.chart-tooltip::after { position: absolute; bottom: -3px; left: calc(50% - 3px); width: 6px; height: 6px; transform: rotate(45deg); background: #30313a; content: ''; }
.more-button { padding: 1px 3px; border: 0; color: #9c9da5; background: transparent; cursor: pointer; letter-spacing: 1px; }
.top-book-list { margin-top: 13px; }
.top-book { display: flex; min-height: 43px; align-items: center; gap: 9px; border-bottom: 1px solid #f1f1f3; }
.rank { width: 14px; color: #a1a1a9; font-size: 8px; }
.mini-cover { display: grid; width: 28px; height: 35px; flex: 0 0 auto; place-items: center; border-radius: 2px 4px 4px 2px; box-shadow: inset 2px 0 0 rgba(0,0,0,.08), 1px 1px 2px rgba(30,30,30,.1); color: rgba(45,40,44,.68); font-family: 'DM Serif Display', Georgia, serif; font-size: 7px; text-align: center; }
.cover-lavender { color: #514762; background: linear-gradient(140deg, #ded4e7, #a798bc); }
.cover-peach { color: #814f46; background: linear-gradient(140deg, #f3d9c8, #df9a7e); }
.cover-sage { color: #405447; background: linear-gradient(140deg, #d5dfc7, #8ca185); }
.cover-blue { color: #42526b; background: linear-gradient(140deg, #d3dae9, #8797b0); }
.cover-yellow { color: #6e5635; background: linear-gradient(140deg, #f3e7c7, #dfc181); }
.cover-plum { color: #644a59; background: linear-gradient(140deg, #e1ccdb, #ad89a5); }
.top-book-info { display: grid; min-width: 0; gap: 4px; }
.top-book-info strong { overflow: hidden; color: #46474f; font-size: 8px; font-weight: 500; text-overflow: ellipsis; white-space: nowrap; }
.top-book-info small { color: #9b9ca4; font-size: 7px; }
.top-book-sold { display: grid; gap: 2px; margin-left: auto; color: #484951; font-size: 9px; text-align: right; }
.top-book-sold small { color: #a0a0a7; font-size: 7px; }
.view-all-link { display: flex; width: 100%; justify-content: space-between; margin-top: 9px; padding: 3px 0; border: 0; color: #bb6651; background: transparent; cursor: pointer; font-size: 8px; font-weight: 500; }
.orders-panel { margin-top: 14px; overflow: hidden; }
.orders-panel-header { padding: 15px 16px 13px; }
.view-all-button { padding: 3px 0; border: 0; color: #bd6853; background: transparent; cursor: pointer; font-size: 8px; }
.view-all-button span { margin-left: 5px; }
.table-scroll { width: 100%; overflow-x: auto; }
.data-table { width: 100%; border-collapse: collapse; text-align: left; }
.data-table thead { background: #fbfbfc; }
.data-table th { height: 32px; padding: 0 10px; color: #9697a0; font-size: 7px; font-weight: 500; letter-spacing: .075em; white-space: nowrap; }
.data-table td { height: 55px; padding: 0 10px; border-top: 1px solid #f0f0f2; color: #656671; font-size: 8px; white-space: nowrap; }
.data-table th:first-child, .data-table td:first-child { padding-left: 16px; }
.data-table th:last-child, .data-table td:last-child { padding-right: 14px; }
.order-id { color: #4a4b54 !important; font-size: 8px !important; font-weight: 500; }
.customer-cell, .book-product { display: flex; align-items: center; gap: 8px; }
.customer-avatar { display: grid; width: 25px; height: 25px; flex: 0 0 auto; place-items: center; border-radius: 50%; color: #695b89; background: #eeeaf6; font-size: 7px; font-weight: 600; }
.avatar-amber { color: #936c43; background: #faf0dc; }.avatar-blue { color: #5e7694; background: #e6eef7; }.avatar-green { color: #5f8168; background: #e7f2e9; }.avatar-red { color: #9c6666; background: #f8eaea; }.avatar-violet { color: #695b89; background: #eeeaf6; }
.customer-cell > span:last-child, .book-product > span:last-child { display: grid; min-width: 0; gap: 4px; }
.customer-cell strong, .book-product strong { overflow: hidden; max-width: 190px; color: #45464f; font-size: 8px; font-weight: 500; text-overflow: ellipsis; }
.customer-cell small, .book-product small { color: #a0a1a8; font-size: 7px; }
.book-cell { overflow: hidden; max-width: 175px; color: #71727c !important; text-overflow: ellipsis; }
.date-cell { color: #92939d !important; font-size: 7px !important; }
.amount-cell { color: #42434b !important; font-weight: 500; }
.status-pill { display: inline-flex; align-items: center; gap: 5px; padding: 5px 7px; border-radius: 20px; font-size: 7px; }
.status-pill i { width: 5px; height: 5px; border-radius: 50%; background: currentColor; }
.status-amber { color: #a2752b; background: #fbf3e2; }.status-blue { color: #5578a4; background: #eaf1f9; }.status-green { color: #548466; background: #eaf4ed; }.status-red { color: #a65d60; background: #faeded; }
.row-more { padding: 3px 5px; border: 0; color: #9697a0; background: transparent; cursor: pointer; letter-spacing: 1px; }
.row-print { padding: 5px 8px; border: 1px solid #e7e7eb; border-radius: 4px; color: #656671; background: #fff; cursor: pointer; font: inherit; }
.row-print:hover { border-color: #c87961; color: #bd6853; }
.print-receipt { display: none; }
.content-footer { display: flex; justify-content: space-between; padding: 15px 2px; color: #a0a1aa; font-size: 8px; }
.content-footer > span:last-child span { color: #cd927c; }
.full-panel { margin-top: 4px; overflow: hidden; }
.list-panel-header { align-items: center; padding: 17px 17px 15px; }
.list-panel-header h2 { display: flex; align-items: center; gap: 9px; font-size: 12px; }
.subtle-count { padding: 4px 7px; border: 1px solid #eeeeF1; border-radius: 4px; color: #888a94; font-size: 8px; font-weight: 400; }
.list-panel-header p { font-size: 9px; }
.books-table .mini-cover { width: 32px; height: 42px; font-size: 8px; }
.book-product strong { max-width: 245px; }
.category-pill { padding: 5px 8px; border-radius: 12px; color: #75727d; background: #f1eff4; font-size: 8px; }
.stock-low { color: #bd7658; font-weight: 500; }
.list-footer { display: flex; align-items: center; justify-content: space-between; min-height: 52px; padding: 0 16px; border-top: 1px solid #f0f0f2; color: #92939d; font-size: 8px; }
.list-footer > div { display: flex; gap: 6px; }
.list-footer button { height: 27px; padding: 0 9px; border: 1px solid #e7e7eb; border-radius: 4px; color: #63656f; background: #fff; cursor: pointer; font-size: 8px; }
.list-footer button:disabled { color: #bcbcc3; background: #fafafa; cursor: default; }
.filter-select select, .settings-field select { height: 31px; padding: 0 24px 0 9px; border: 1px solid #e9e9ed; border-radius: 5px; color: #676974; background: #fff; font-size: 8px; }
.empty-state { height: 90px !important; color: #999aa3 !important; text-align: center; }
.profile-link { border: 0; color: #bb6651; background: transparent; cursor: pointer; font-size: 8px; }
.settings-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); align-items: start; gap: 13px; }
.settings-panel { padding: 17px; }
.settings-panel > .panel-header { margin-bottom: 21px; }
.settings-panel > .panel-header h2 { font-size: 12px; }
.settings-field { display: grid; gap: 7px; margin: 0 0 15px; color: #656671; font-size: 9px; }
.settings-field input, .settings-field select, .settings-field textarea { width: 100%; min-height: 34px; padding: 8px 10px; border: 1px solid #e8e8ed; border-radius: 5px; color: #45464f; background: white; font-size: 9px; }
.settings-field textarea { resize: vertical; }
.toggle-setting { position: relative; display: flex; align-items: center; justify-content: space-between; gap: 15px; min-height: 63px; border-top: 1px solid #f0f0f2; cursor: pointer; }
.toggle-setting > span { display: grid; gap: 5px; }
.toggle-setting strong { color: #555660; font-size: 9px; font-weight: 500; }
.toggle-setting small { color: #9697a0; font-size: 8px; }
.toggle-setting input { position: absolute; width: 1px; height: 1px; opacity: 0; }
.toggle-setting > i { position: relative; width: 29px; height: 17px; flex: 0 0 auto; border-radius: 10px; background: #dedee4; transition: background .15s; }
.toggle-setting > i::after { position: absolute; top: 3px; left: 3px; width: 11px; height: 11px; border-radius: 50%; background: white; box-shadow: 0 1px 2px rgba(0,0,0,.12); transition: transform .15s; content: ''; }
.toggle-setting input:checked + i { background: #c87961; }
.toggle-setting input:checked + i::after { transform: translateX(12px); }
.toast-message { position: fixed; z-index: 30; right: 24px; bottom: 24px; display: flex; align-items: center; gap: 10px; max-width: calc(100vw - 32px); padding: 13px 17px; border: 1px solid #e8e8ec; border-radius: 7px; color: #484950; background: #fff; box-shadow: 0 7px 25px rgba(36,38,47,.14); font-size: 10px; }
.toast-message > span { display: grid; width: 18px; height: 18px; place-items: center; border-radius: 50%; color: #4c8560; background: #e8f3eb; font-size: 10px; }
.modal-backdrop { position: fixed; z-index: 25; inset: 0; display: grid; place-items: center; overflow-y: auto; padding: 20px; background: rgba(28,29,37,.48); backdrop-filter: blur(3px); }
.book-modal { position: relative; width: min(100%, 430px); max-height: calc(100vh - 40px); overflow-y: auto; padding: 27px; border: 1px solid #eeeef1; border-radius: 11px; background: #fff; box-shadow: 0 18px 65px rgba(0,0,0,.16); }
.modal-close { position: absolute; top: 13px; right: 15px; width: 28px; height: 28px; border: 0; border-radius: 5px; color: #888a94; background: transparent; cursor: pointer; font-size: 21px; }
.modal-close:hover { background: #f4f4f6; }
.modal-book-icon { display: grid; width: 35px; height: 35px; place-items: center; border-radius: 8px; color: #bd6c54; background: #fcf0eb; font-size: 19px; }
.book-modal h2 { margin: 15px 0 5px; color: #303138; font-family: 'DM Serif Display', Georgia, serif; font-size: 24px; font-weight: 400; }
.book-modal > p { margin: 0 0 20px; color: #898b95; font-size: 9px; line-height: 1.6; }
.book-form { display: grid; gap: 12px; }
.book-form label { display: grid; gap: 6px; color: #656671; font-size: 8px; font-weight: 500; }
.book-form input, .book-form select { width: 100%; height: 34px; padding: 0 9px; border: 1px solid #e5e5ea; border-radius: 5px; outline: 0; color: #34353d; background: #fff; font-size: 9px; }
.book-form input::placeholder { color: #b1b2b9; }
.book-form input:focus, .book-form select:focus { border-color: #c87961; }
.form-pair { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.form-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 7px; padding-top: 14px; border-top: 1px solid #f0f0f2; }
.sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; }
.sidebar-scrim { display: none; }
.toast-enter-active, .toast-leave-active, .modal-enter-active, .modal-leave-active { transition: opacity .18s ease; }
.modal-enter-active .book-modal, .modal-leave-active .book-modal { transition: transform .18s ease; }
.toast-enter-from, .toast-leave-to, .modal-enter-from, .modal-leave-to { opacity: 0; }
.modal-enter-from .book-modal, .modal-leave-to .book-modal { transform: translateY(10px); }
@media (min-width: 1500px) { .page-wrap { padding-right: 58px; padding-left: 58px; } }
@media (max-width: 1150px) {
  .sidebar { width: 215px; }
  .main-content { margin-left: 215px; }
  .page-wrap { padding-right: 3%; padding-left: 3%; }
  .topbar { padding-right: 3%; padding-left: 3%; }
  .stat-grid { gap: 9px; }
  .stat-card { padding-right: 11px; padding-left: 11px; }
  .dashboard-grid { grid-template-columns: minmax(0, 1.35fr) minmax(250px, 1fr); gap: 9px; }
}
@media (max-width: 850px) {
  .sidebar { z-index: 22; transform: translateX(-100%); transition: transform .22s ease; }
  .sidebar.sidebar-open { transform: translateX(0); }
  .sidebar-scrim { position: fixed; z-index: 21; inset: 0; display: block; border: 0; background: rgba(24,25,31,.45); }
  .main-content { margin-left: 0; }
  .mobile-menu { display: grid; width: 29px; height: 29px; place-items: center; padding: 0; border: 1px solid #e7e7eb; border-radius: 5px; background: #fff; cursor: pointer; }
  .mobile-menu svg { width: 16px; height: 16px; fill: none; stroke: #6f707a; stroke-width: 1.5; stroke-linecap: round; }
  .topbar { gap: 12px; padding: 0 22px; }
  .breadcrumbs { margin-right: auto; }
  .page-wrap { padding-right: 22px; padding-left: 22px; }
  .topbar-actions { gap: 13px; }
  .stat-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .dashboard-grid { grid-template-columns: minmax(0, 1.3fr) minmax(250px, 1fr); }
}
@media (max-width: 600px) {
  .topbar { height: 58px; padding: 0 14px; }
  .breadcrumbs { gap: 7px; font-size: 9px; }
  .global-search { width: 34px; height: 32px; justify-content: center; padding: 0; border-color: transparent; background: transparent; }
  .global-search input, .global-search kbd { display: none; }
  .global-search svg { width: 17px; height: 17px; }
  .topbar-actions { gap: 9px; }
  .topbar-divider, .help-button { display: none; }
  .page-wrap { padding: 25px 14px 15px; }
  .page-heading { align-items: flex-start; flex-direction: column; gap: 14px; margin-bottom: 17px; }
  .page-heading h1 { font-size: 21px; }
  .heading-actions { align-self: stretch; }
  .heading-actions .button-primary { margin-left: auto; }
  .stat-grid { gap: 9px; }
  .stat-card { height: 120px; padding: 12px; }
  .stat-number { font-size: 21px; }
  .stat-sparkline { width: 52px; opacity: .44; }
  .dashboard-grid { grid-template-columns: 1fr; gap: 10px; margin-top: 10px; }
  .sales-panel { height: 276px; }
  .top-books-panel { height: 276px; }
  .orders-panel { margin-top: 10px; }
  .orders-panel-header { padding: 14px 12px; }
  .data-table { min-width: 680px; }
  .books-table { min-width: 700px; }
  .content-footer > span:last-child { display: none; }
  .list-panel-header { align-items: flex-start; }
  .settings-grid { grid-template-columns: 1fr; }
  .toast-message { right: 12px; bottom: 12px; }
}
@media (max-width: 370px) {
  .page-wrap { padding-right: 11px; padding-left: 11px; }
  .stat-card { padding: 10px; }
  .stat-top { font-size: 8px; }
  .stat-icon { width: 25px; height: 25px; }
  .stat-number { font-size: 19px; }
  .stat-foot { gap: 4px; font-size: 7px; }
  .page-heading h1 { font-size: 19px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
}
@media print {
  @page { margin: 18mm; }
  body * { visibility: hidden !important; }
  .print-receipt, .print-receipt * { visibility: visible !important; }
  .print-receipt {
    position: absolute;
    top: 0;
    left: 0;
    display: block !important;
    width: 100%;
    max-width: 720px;
    margin: 0 auto;
    color: #24252b;
    background: #fff;
    font: 12px Arial, sans-serif;
  }
  .print-receipt header { padding-bottom: 16px; border-bottom: 2px solid #24252b; text-align: center; }
  .print-store-name { margin: 0 0 8px; font-size: 15px; font-weight: 700; }
  .print-receipt h1 { margin: 0; font-size: 22px; }
  .print-order-details { margin: 20px 0; }
  .print-order-details div { display: flex; justify-content: space-between; padding: 5px 0; }
  .print-order-details dt { font-weight: 700; }
  .print-order-details dd { margin: 0; }
  .print-customer { margin: 20px 0; }
  .print-receipt h2 { margin: 0 0 8px; font-size: 14px; }
  .print-customer p { margin: 4px 0; }
  .print-receipt table { width: 100%; border-collapse: collapse; }
  .print-receipt th, .print-receipt td { padding: 9px 0; border-bottom: 1px solid #d5d5d5; text-align: left; }
  .print-receipt th:last-child, .print-receipt td:last-child { text-align: right; }
  .print-thank-you { margin-top: 24px; text-align: center; }
}
.theme-button { width: 20px; height: 24px; }
.theme-button:hover { color: #bd6853; }
.admin-shell, .topbar, .stat-card, .panel, .settings-field input, .settings-field select, .settings-field textarea, .book-modal {
  transition: background-color .2s ease, border-color .2s ease, color .2s ease;
}
.admin-shell[data-theme="dark"] {
  color-scheme: dark;
  color: #e8e8ed;
  background: #191a20;
}
.admin-shell[data-theme="dark"] .topbar {
  border-color: #34353d;
  background: rgba(31,32,39,.96);
}
.admin-shell[data-theme="dark"] .breadcrumbs strong,
.admin-shell[data-theme="dark"] .page-heading h1,
.admin-shell[data-theme="dark"] .stat-number,
.admin-shell[data-theme="dark"] .chart-summary > strong {
  color: #eeedf0;
}
.admin-shell[data-theme="dark"] .breadcrumb-slash,
.admin-shell[data-theme="dark"] .breadcrumbs > span:first-child,
.admin-shell[data-theme="dark"] .page-subtitle,
.admin-shell[data-theme="dark"] .eyebrow,
.admin-shell[data-theme="dark"] .chart-summary small {
  color: #a1a1ad;
}
.admin-shell[data-theme="dark"] .global-search {
  border-color: #3a3b44;
  background: #25262e;
}
.admin-shell[data-theme="dark"] .global-search input,
.admin-shell[data-theme="dark"] .global-search input::placeholder {
  color: #c6c6ce;
}
.admin-shell[data-theme="dark"] .global-search kbd,
.admin-shell[data-theme="dark"] .mobile-menu {
  border-color: #41424b;
  color: #c1c1ca;
  background: #2a2b33;
}
.admin-shell[data-theme="dark"] .icon-button svg,
.admin-shell[data-theme="dark"] .help-button svg,
.admin-shell[data-theme="dark"] .mobile-menu svg {
  stroke: #b7b7c1;
}
.admin-shell[data-theme="dark"] .topbar-divider {
  background: #42434b;
}
.admin-shell[data-theme="dark"] .help-button {
  color: #c3c3cc;
}
.admin-shell[data-theme="dark"] .notification-popover,
.admin-shell[data-theme="dark"] .stat-card,
.admin-shell[data-theme="dark"] .panel,
.admin-shell[data-theme="dark"] .book-modal,
.admin-shell[data-theme="dark"] .toast-message {
  border-color: #363740;
  color: #e8e8ed;
  background: #24252d;
}
.admin-shell[data-theme="dark"] .notification-popover strong,
.admin-shell[data-theme="dark"] .panel-header h2,
.admin-shell[data-theme="dark"] .list-panel-header h2,
.admin-shell[data-theme="dark"] .settings-panel > .panel-header h2 {
  color: #e8e8ed;
}
.admin-shell[data-theme="dark"] .notification-popover span,
.admin-shell[data-theme="dark"] .panel-header p,
.admin-shell[data-theme="dark"] .stat-top,
.admin-shell[data-theme="dark"] .stat-foot,
.admin-shell[data-theme="dark"] .content-footer,
.admin-shell[data-theme="dark"] .list-footer,
.admin-shell[data-theme="dark"] .book-modal > p {
  color: #a4a4b0;
}
.admin-shell[data-theme="dark"] .button-outline,
.admin-shell[data-theme="dark"] .select-button,
.admin-shell[data-theme="dark"] .filter-select select,
.admin-shell[data-theme="dark"] .list-footer button {
  border-color: #42434d;
  color: #d3d3da;
  background: #2a2b33;
}
.admin-shell[data-theme="dark"] .button-outline:hover,
.admin-shell[data-theme="dark"] .list-footer button:hover:not(:disabled) {
  border-color: #5a5b65;
  background: #31323b;
}
.admin-shell[data-theme="dark"] .chart-gridlines i {
  border-color: #393a43;
}
.admin-shell[data-theme="dark"] .chart-column {
  color: #a1a1ad;
}
.admin-shell[data-theme="dark"] .chart-column > i {
  background: #45404f;
}
.admin-shell[data-theme="dark"] .chart-column > i.chart-bar-highlight {
  background: #c77b63;
}
.admin-shell[data-theme="dark"] .more-button,
.admin-shell[data-theme="dark"] .row-more {
  color: #aaaab5;
}
.admin-shell[data-theme="dark"] .data-table thead {
  background: #292a32;
}
.admin-shell[data-theme="dark"] .data-table th {
  color: #a6a6b1;
}
.admin-shell[data-theme="dark"] .data-table td,
.admin-shell[data-theme="dark"] .list-footer,
.admin-shell[data-theme="dark"] .toggle-setting {
  border-color: #383941;
}
.admin-shell[data-theme="dark"] .data-table td {
  color: #c7c7cf;
}
.admin-shell[data-theme="dark"] .order-id,
.admin-shell[data-theme="dark"] .amount-cell,
.admin-shell[data-theme="dark"] .customer-cell strong,
.admin-shell[data-theme="dark"] .book-product strong {
  color: #e2e1e7 !important;
}
.admin-shell[data-theme="dark"] .customer-cell small,
.admin-shell[data-theme="dark"] .book-product small,
.admin-shell[data-theme="dark"] .date-cell {
  color: #a6a6b1 !important;
}
.admin-shell[data-theme="dark"] .avatar-amber { color: #efc47e; background: #463c2b; }
.admin-shell[data-theme="dark"] .avatar-blue { color: #a7c7ed; background: #2c3949; }
.admin-shell[data-theme="dark"] .avatar-green { color: #9ed1aa; background: #2c4033; }
.admin-shell[data-theme="dark"] .avatar-red { color: #e6a3a4; background: #452f33; }
.admin-shell[data-theme="dark"] .avatar-violet { color: #c7b5ee; background: #393247; }
.admin-shell[data-theme="dark"] .status-amber { color: #e7bd72; background: #413726; }
.admin-shell[data-theme="dark"] .status-blue { color: #9dbbe1; background: #2c394a; }
.admin-shell[data-theme="dark"] .status-green { color: #9bd0a7; background: #2b4032; }
.admin-shell[data-theme="dark"] .status-red { color: #e49b9c; background: #462e32; }
.admin-shell[data-theme="dark"] .subtle-count,
.admin-shell[data-theme="dark"] .category-pill {
  border-color: #45454f;
  color: #c1c0ca;
  background: #33313a;
}
.admin-shell[data-theme="dark"] .stock-low {
  color: #e5a181;
}
.admin-shell[data-theme="dark"] .list-footer button:disabled {
  color: #777782;
  background: #25262d;
}
.admin-shell[data-theme="dark"] .filter-select select,
.admin-shell[data-theme="dark"] .settings-field input,
.admin-shell[data-theme="dark"] .settings-field select,
.admin-shell[data-theme="dark"] .settings-field textarea,
.admin-shell[data-theme="dark"] .book-form input,
.admin-shell[data-theme="dark"] .book-form select {
  border-color: #45464f;
  color: #e0dfe5;
  background: #2a2b33;
}
.admin-shell[data-theme="dark"] .settings-field,
.admin-shell[data-theme="dark"] .book-form label,
.admin-shell[data-theme="dark"] .toggle-setting strong {
  color: #d0cfd7;
}
.admin-shell[data-theme="dark"] .settings-field input::placeholder,
.admin-shell[data-theme="dark"] .book-form input::placeholder,
.admin-shell[data-theme="dark"] .toggle-setting small {
  color: #9999a5;
}
.admin-shell[data-theme="dark"] .toggle-setting {
  border-color: #383941;
}
.admin-shell[data-theme="dark"] .empty-state {
  color: #b0b0ba !important;
}
.admin-shell[data-theme="dark"] .book-modal h2 {
  color: #eeedf0;
}
.admin-shell[data-theme="dark"] .form-actions {
  border-color: #3a3b43;
}
.admin-shell[data-theme="dark"] .modal-close {
  color: #bbbcc5;
}
.admin-shell[data-theme="dark"] .modal-close:hover {
  background: #373840;
}
.admin-shell[data-theme="dark"] .toast-message {
  box-shadow: 0 7px 25px rgba(0,0,0,.35);
}
</style>
