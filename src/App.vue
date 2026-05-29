<template>
  <div class="app-shell">
    <header class="app-hero">
      <nav class="topbar">
        <div class="brand-lockup">
          <span class="brand-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24">
              <path d="M4 19V5" />
              <path d="M4 19h16" />
              <path d="M7 16l3-4 3 2 5-7" />
              <path d="M17 7h3v3" />
            </svg>
          </span>
          <span>Sales Assistant Frontend</span>
        </div>

        <div class="top-actions">
          <label class="api-control" title="API base URL">
            <span>API</span>
            <input v-model="apiBase" @change="saveApiBase" placeholder="http://localhost:3000" />
          </label>
          <button class="ghost-button" @click="refreshData">
            <span class="button-icon" aria-hidden="true">
              <RefreshCw />
            </span>
            Refresh data
          </button>
        </div>
      </nav>

      <div class="hero-content">
        <div>
          <h1>Sales Quotation Assistant</h1>
          <p>Search customer history, check pricing, and build quotations faster.</p>
          <p v-if="connectionMessage" :class="['connection-status', connectionOk ? 'is-ok' : 'is-error']">
            {{ connectionMessage }}
          </p>
        </div>
        <div class="hero-art" aria-hidden="true">
          <div class="clipboard">
            <span></span>
            <span></span>
            <span></span>
          </div>
          <div class="lens"></div>
        </div>
      </div>

      <div class="quick-actions">
        <button class="quick-card" @click="focusSection('search')">
          <span class="quick-icon blue" aria-hidden="true">
            <UserRoundSearch />
          </span>
          <span>
            <strong>Search Customer</strong>
            <small>Find customers, view purchase history and recent activity.</small>
          </span>
          <span class="arrow-icon" aria-hidden="true">-&gt;</span>
        </button>

        <button class="quick-card" @click="focusSection('pricing')">
          <span class="quick-icon purple" aria-hidden="true">
            <Tag />
          </span>
          <span>
            <strong>Check Item Pricing</strong>
            <small>View last price, average price and pricing insights.</small>
          </span>
          <span class="arrow-icon" aria-hidden="true">-&gt;</span>
        </button>

        <button class="quick-card" @click="focusSection('quotation')">
          <span class="quick-icon teal" aria-hidden="true">
            <FileText />
          </span>
          <span>
            <strong>Build Quotation</strong>
            <small>Add items, set quantities and generate quotation.</small>
          </span>
          <span class="arrow-icon" aria-hidden="true">-&gt;</span>
        </button>
      </div>
    </header>

    <main class="workspace">
      <section id="search-section" class="panel search-panel">
        <div class="section-heading">
          <h2>Customer &amp; Item Search</h2>
        </div>

        <div class="search-row">
          <input
            v-model="searchQuery"
            class="input"
            placeholder="Search by customer name, item name, or phone number..."
            @keyup.enter="runSearch"
          />
          <input v-model.number="searchLimit" type="number" min="1" max="100" class="input limit-input" />
          <button class="icon-button primary" @click="runSearch" title="Search">
            <Search aria-hidden="true" />
          </button>
        </div>

        <div class="tabs">
          <button
            v-for="tab in tabs"
            :key="tab.key"
            :class="['tab', activeTab === tab.key ? 'tab-active' : '']"
            @click="setActiveTab(tab.key)"
          >
            <span class="mini-icon" aria-hidden="true">
              <component :is="tab.icon" />
            </span>
            {{ tab.label }}
          </button>
        </div>

        <div class="result-meta">
          <span>Top results</span>
          <strong>{{ searchResults.length }}</strong>
          <span>results found</span>
        </div>

        <div v-if="searchLoading" class="empty-state">Searching...</div>
        <div v-else-if="searchError" class="empty-state error-box">{{ searchError }}</div>
        <div v-else-if="searchResults.length === 0" class="empty-state">
          Search customers, items, quotations, contacts, accounts, or phones.
        </div>

        <div v-else class="customer-list">
          <article
            v-for="result in paginatedSearchResults"
            :key="result._key"
            :class="['customer-card', selectedResultKey === result._key ? 'is-selected' : '']"
            @click="openResult(result)"
          >
            <div class="customer-card-top">
              <div class="avatar" :style="{ '--avatar-hue': avatarHue(result._title) }">
                {{ initials(result._title) }}
              </div>
              <div class="customer-title">
                <h3>{{ result._title }}</h3>
                <span class="pill">{{ result._typeLabel }}</span>
                <p>{{ result._subtitle }}</p>
                <p v-if="result._contact" class="inline-detail">{{ result._contact }}</p>
              </div>
              <button class="view-button" @click.stop="openResult(result)">View</button>
            </div>

            <div class="metric-row">
              <div v-for="entry in result._meta" :key="entry.label" class="compact-metric">
                <span>{{ entry.label }}</span>
                <strong>{{ entry.value }}</strong>
              </div>
            </div>
          </article>

          <div v-if="searchTotalPages > 1" class="pagination">
            <button class="page-button" :disabled="searchPage === 1" @click="searchPage -= 1">
              Previous
            </button>
            <span>Page {{ searchPage }} of {{ searchTotalPages }}</span>
            <button class="page-button" :disabled="searchPage === searchTotalPages" @click="searchPage += 1">
              Next
            </button>
          </div>
        </div>
      </section>

      <aside class="panel detail-panel">
        <div class="section-heading inline-heading">
          <span class="heading-icon" aria-hidden="true">
            <UserRound />
          </span>
          <h2>{{ selectedDetail ? detailHeading : 'Customer Details' }}</h2>
        </div>

        <div v-if="detailLoading" class="empty-state">Loading details...</div>
        <div v-else-if="detailError" class="empty-state error-box">{{ detailError }}</div>
        <div v-else-if="!selectedDetail" class="empty-state">Select a result to see activity, purchase summary, and recommendations.</div>

        <div v-else class="detail-content">
          <div class="profile-row">
            <div class="avatar avatar-large" :style="{ '--avatar-hue': avatarHue(selectedDetailTitle) }">
              {{ initials(selectedDetailTitle) }}
            </div>
            <div>
              <h3>{{ selectedDetailTitle }}</h3>
              <span class="pill">{{ selectedDetailTypeLabel }}</span>
              <p v-for="line in detailContactLines" :key="line">{{ line }}</p>
            </div>
          </div>

          <div class="detail-metrics">
            <div v-for="metric in detailMetrics" :key="metric.label" class="metric-card">
              <span class="metric-icon" aria-hidden="true">
                <component :is="metric.icon" />
              </span>
              <span>{{ metric.label }}</span>
              <strong>{{ metric.value }}</strong>
            </div>
          </div>

          <div class="info-block">
            <div class="block-title">
              <h3>Recent Purchases</h3>
            </div>
            <div v-if="recentPurchases.length === 0" class="mini-empty">No purchase rows found.</div>
            <article v-for="purchase in recentPurchases" :key="purchase.key" class="purchase-row">
              <div class="item-thumb product-mark">
                {{ productLetters(purchase.name) }}
              </div>
              <div>
                <strong>{{ purchase.name }}</strong>
                <span>{{ purchase.detail }}</span>
              </div>
              <strong class="money">{{ purchase.amount }}</strong>
            </article>
          </div>

          <div class="info-block">
            <div class="block-title">
              <h3>Recommended Items</h3>
              <button class="text-button" @click="focusSection('quotation')">View all items</button>
            </div>
            <div class="recommend-grid">
              <article v-for="item in recommendedItems" :key="item.name" class="recommend-card">
                <div class="item-thumb product-mark">
                  {{ productLetters(item.name) }}
                </div>
                <strong>{{ item.name }}</strong>
              </article>
            </div>
          </div>
        </div>
      </aside>

      <section id="pricing-section" class="panel pricing-panel">
        <div class="panel-title-row">
          <div class="section-heading inline-heading">
            <span class="heading-icon purple" aria-hidden="true">
              <Tag />
            </span>
            <div>
              <h2>Pricing Insights</h2>
              <p>Get pricing information for items.</p>
            </div>
          </div>
          <div class="pricing-search">
            <input v-model="pricingForm.item_name" class="input" placeholder="Search item for pricing..." @keyup.enter="lookupPricing" />
            <button class="icon-button" @click="lookupPricing" title="Check pricing">
              <Search aria-hidden="true" />
            </button>
          </div>
        </div>

        <div class="pricing-body">
          <div class="pricing-item">
            <div class="item-thumb large product-mark">
              {{ productLetters(pricingDisplay.item) }}
            </div>
            <div>
              <input v-model="pricingForm.customer_name" class="plain-input" placeholder="Customer name" />
              <strong>{{ pricingDisplay.item }}</strong>
              <span>{{ pricingDisplay.category }}</span>
            </div>
          </div>

          <div class="price-stat">
            <span>Last Price</span>
            <strong>{{ pricingDisplay.last }}</strong>
          </div>
          <div class="price-stat">
            <span>Average Price</span>
            <strong>{{ pricingDisplay.average }}</strong>
          </div>
          <div class="price-stat suggested">
            <span>Suggested Price</span>
            <strong>{{ pricingDisplay.suggested }}</strong>
          </div>
          <button class="button" @click="addPricingToQuote">Add to Quotation</button>
        </div>

        <div v-if="pricingLoading" class="empty-state">Loading pricing...</div>
        <div v-else-if="pricingError" class="empty-state error-box">{{ pricingError }}</div>
      </section>

      <section id="quotation-section" class="panel quotation-panel">
        <div class="panel-title-row">
          <div class="section-heading inline-heading">
            <span class="heading-icon blue" aria-hidden="true">
              <FileText />
            </span>
            <div>
              <h2>Quotation Builder</h2>
              <p>Add items and generate a quotation.</p>
            </div>
          </div>
          <div class="row-actions">
            <button class="ghost-button" @click="resetQuote">Clear all</button>
            <button class="button" @click="generateQuotation">Generate Quotation</button>
          </div>
        </div>

        <div class="quote-fields">
          <label>
            <span>Customer</span>
            <input v-model="quotation.customer_name" class="input" placeholder="Customer name" />
          </label>
          <label>
            <span>Currency</span>
            <select v-model="quotation.currency" class="input">
              <option>KES</option>
              <option>USD</option>
              <option>EUR</option>
            </select>
          </label>
          <label>
            <span>Notes (optional)</span>
            <input v-model="quotation.notes" class="input" placeholder="Add notes for this quotation..." />
          </label>
        </div>

        <div class="quote-grid">
          <div class="quote-search-box">
            <div class="quote-search-head">
              <h3>Search Items</h3>
              <input v-model="quoteSearch" class="input" placeholder="Search item name..." @keyup.enter="searchQuoteCatalog" />
            </div>
            <div v-if="quoteCatalogLoading" class="empty-state compact">Searching quote catalog...</div>
            <div v-else-if="quoteCatalogError" class="empty-state error-box compact">{{ quoteCatalogError }}</div>
            <div v-else class="item-list">
              <article v-for="item in paginatedQuoteCatalog" :key="item.item_id || item.item_name" class="item-row">
                <div class="item-thumb product-mark">
                  {{ productLetters(item.item_name) }}
                </div>
                <div>
                  <strong>{{ item.item_name }}</strong>
                  <span>Recent: {{ formatMoney(item.most_recent_rate) }} - Avg: {{ formatMoney(item.average_rate) }}</span>
                </div>
                <button class="small-add" @click="addQuoteLine(item)">
                  <span aria-hidden="true">+</span>
                  Add
                </button>
              </article>

              <div v-if="quoteCatalogTotalPages > 1" class="pagination compact-pagination">
                <button class="page-button" :disabled="quoteCatalogPage === 1" @click="quoteCatalogPage -= 1">
                  Previous
                </button>
                <span>Page {{ quoteCatalogPage }} of {{ quoteCatalogTotalPages }}</span>
                <button class="page-button" :disabled="quoteCatalogPage === quoteCatalogTotalPages" @click="quoteCatalogPage += 1">
                  Next
                </button>
              </div>
            </div>
          </div>

          <div class="quote-lines-box">
            <h3>Quotation Items ({{ quotation.items.length }})</h3>
            <div v-if="quotation.items.length === 0" class="empty-state compact">No quotation lines added yet.</div>
            <div v-else class="quote-table-wrap">
              <table class="quote-table">
                <thead>
                  <tr>
                    <th>Item</th>
                    <th>Qty</th>
                    <th>Unit Price</th>
                    <th>Total</th>
                    <th>Action</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(line, index) in quotation.items" :key="`${line.item_name}-${index}`">
                    <td>
                      <div class="quote-item-name">
                        <div class="item-thumb mini">
                          {{ productLetters(line.item_name) }}
                        </div>
                        <span>{{ line.item_name }}</span>
                      </div>
                      <select v-model="line.pricing_strategy" class="strategy-select">
                        <option value="minimum">Minimum</option>
                        <option value="average">Average</option>
                        <option value="most_common">Most Common</option>
                        <option value="most_recent">Most Recent</option>
                        <option value="maximum">Maximum</option>
                        <option value="manual">Manual</option>
                      </select>
                    </td>
                    <td>
                      <div class="qty-control">
                        <button @click="decrementQty(line)" title="Decrease quantity">
                          <Minus aria-hidden="true" />
                        </button>
                        <input v-model.number="line.qty" type="number" min="1" />
                        <button @click="line.qty += 1" title="Increase quantity">
                          <Plus aria-hidden="true" />
                        </button>
                      </div>
                    </td>
                    <td>
                      <input
                        v-model.number="line.unit_rate"
                        type="number"
                        min="0"
                        step="0.01"
                        class="rate-input"
                        :disabled="line.pricing_strategy !== 'manual'"
                      />
                      <span v-if="line.pricing_strategy !== 'manual'" class="readonly-rate">{{ formatMoney(resolveLineRate(line)) }}</span>
                    </td>
                    <td>{{ formatMoney(resolveLineRate(line) * Number(line.qty || 0)) }}</td>
                    <td>
                      <button class="delete-button" @click="removeQuoteLine(index)" title="Remove item">
                        <Trash2 aria-hidden="true" />
                      </button>
                    </td>
                  </tr>
                </tbody>
              </table>
              <div class="totals">
                <span>Subtotal</span>
                <strong>{{ formatMoney(quoteSubtotal) }}</strong>
                <span>Total</span>
                <strong class="total-value">{{ formatMoney(quoteSubtotal) }}</strong>
              </div>
            </div>
          </div>
        </div>

        <div v-if="quotationLoading" class="empty-state">Generating quotation...</div>
        <div v-else-if="quotationError" class="empty-state error-box">{{ quotationError }}</div>
        <div v-else-if="quotationResult" class="quotation-result">
          <strong>Quotation {{ quotationResult.quotation_reference || 'preview' }}</strong>
          <span>{{ quotationResult.line_count || quotation.items.length }} lines - {{ formatMoney(quotationResult.subtotal || quoteSubtotal) }}</span>
        </div>
      </section>

      <section class="feature-strip">
        <article>
          <span class="round-icon blue" aria-hidden="true">
            <Search />
          </span>
          <strong>Smart Search</strong>
          <span>Find customers and items instantly.</span>
        </article>
        <article>
          <span class="round-icon purple" aria-hidden="true">
            <Tag />
          </span>
          <strong>Pricing Insights</strong>
          <span>See last price, average price and suggested price.</span>
        </article>
        <article>
          <span class="round-icon teal" aria-hidden="true">
            <FileText />
          </span>
          <strong>Easy Quotation</strong>
          <span>Add items, set quantities and generate quotations.</span>
        </article>
      </section>
    </main>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import {
  Building2,
  Calendar,
  ChartColumnIncreasing,
  Contact,
  FileText,
  Minus,
  PackageSearch,
  Phone,
  Plus,
  RefreshCw,
  Search,
  Tag,
  Trash2,
  UserRound,
  UserRoundSearch
} from '@lucide/vue'

const DEFAULT_API_BASE = 'http://localhost:3000'
const STORAGE_KEY = 'sales-assistant-api-base'

const tabs = [
  { key: 'customers', label: 'Customers', icon: UserRound },
  { key: 'items', label: 'Items', icon: PackageSearch },
  { key: 'quote/catalog', label: 'Quotations', icon: FileText },
  { key: 'contacts', label: 'Contacts', icon: Contact },
  { key: 'accounts', label: 'Accounts', icon: Building2 },
  { key: 'phones', label: 'Phones', icon: Phone }
]

const activeTab = ref('customers')
const apiBase = ref(localStorage.getItem(STORAGE_KEY) || DEFAULT_API_BASE)
const connectionMessage = ref('')
const connectionOk = ref(false)

const searchQuery = ref('')
const searchLimit = ref(10)
const searchLoading = ref(false)
const searchError = ref('')
const searchResults = ref([])
const selectedResultKey = ref('')
const searchPage = ref(1)
const searchPageSize = 3

const detailLoading = ref(false)
const detailError = ref('')
const selectedDetail = ref(null)
const selectedDetailTitle = ref('')
const selectedDetailType = ref('')

const pricingForm = ref({ customer_name: '', item_name: '' })
const pricingLoading = ref(false)
const pricingError = ref('')
const pricingResult = ref(null)

const crossSellCustomer = ref('')
const crossSellLoading = ref(false)
const crossSellError = ref('')
const crossSellResult = ref(null)

const quoteSearch = ref('')
const quoteCatalogLoading = ref(false)
const quoteCatalogError = ref('')
const quoteCatalog = ref([])
const quoteCatalogPage = ref(1)
const quoteCatalogPageSize = 5

const quotation = ref({
  customer_name: '',
  currency: 'KES',
  notes: '',
  items: []
})
const quotationLoading = ref(false)
const quotationError = ref('')
const quotationResult = ref(null)

const selectedDetailTypeLabel = computed(() => labelForTab(selectedDetailType.value))
const detailHeading = computed(() => selectedDetailType.value === 'customers' ? 'Customer Details' : `${selectedDetailTypeLabel.value} Details`)

const searchTotalPages = computed(() => Math.max(1, Math.ceil(searchResults.value.length / searchPageSize)))
const paginatedSearchResults = computed(() => {
  const start = (searchPage.value - 1) * searchPageSize
  return searchResults.value.slice(start, start + searchPageSize)
})

const quoteCatalogTotalPages = computed(() => Math.max(1, Math.ceil(quoteCatalog.value.length / quoteCatalogPageSize)))
const paginatedQuoteCatalog = computed(() => {
  const start = (quoteCatalogPage.value - 1) * quoteCatalogPageSize
  return quoteCatalog.value.slice(start, start + quoteCatalogPageSize)
})

const detailContactLines = computed(() => {
  const data = selectedDetail.value || {}
  const lines = [
    data.phone || data.phone_number || data.primary_phone_number,
    data.email || data.email_id || data.primary_email
  ]
  return lines.filter(Boolean)
})

const detailMetrics = computed(() => {
  const data = selectedDetail.value || {}
  return [
    {
      label: 'Total purchase',
      value: formatMoney(data.total_amount ?? data.total_spent ?? data.total_purchase ?? data.total_purchase_amount),
      icon: ChartColumnIncreasing
    },
    {
      label: 'Items purchased',
      value: data.item_count ?? data.items_purchased ?? data.purchase_count ?? '-',
      icon: PackageSearch
    },
    {
      label: 'Last purchase',
      value: firstValue(data.last_item_name, data.last_purchase_item, data.recent_item, '-'),
      icon: Tag
    },
    {
      label: 'Last order date',
      value: formatDate(firstValue(data.last_order_date, data.last_purchase_date, data.modified, '')),
      icon: Calendar
    }
  ]
})

const recentPurchases = computed(() => {
  const data = selectedDetail.value || {}
  const rows = firstArray(data.recent_purchases, data.items, data.purchase_history, data.purchases)
  return rows.slice(0, 3).map((row, index) => ({
    key: `${row.item_name || row.name || index}`,
    name: row.item_name || row.name || row.item || 'Purchase item',
    detail: `Qty: ${row.qty ?? row.quantity ?? 1}`,
    amount: formatMoney(row.total_amount ?? row.amount ?? row.line_total ?? row.rate)
  }))
})

const recommendedItems = computed(() => {
  const data = crossSellResult.value || selectedDetail.value || {}
  const rows = firstArray(data.recommendations, data.cross_sell_suggestions, data.suggestions, data.recommended_items)
  if (rows.length > 0) {
    return rows.slice(0, 4).map((row) => ({
      name: row.item_name || row.name || row.item || 'Recommended item'
    }))
  }
  return quoteCatalog.value.slice(0, 4).map((item) => ({ name: item.item_name }))
})

const pricingDisplay = computed(() => {
  const result = pricingResult.value || {}
  const itemName = pricingForm.value.item_name || result.item_name || 'Select an item'
  const last = firstValue(result.last_price, result.most_recent_rate, result.customer_rate, result.rate)
  const average = firstValue(result.average_price, result.average_rate, result.avg_rate)
  const suggested = firstValue(result.suggested_price, result.recommended_rate, average, last)
  return {
    item: itemName,
    category: result.category || result.item_group || 'Pricing profile',
    last: formatMoney(last),
    average: formatMoney(average),
    suggested: formatMoney(suggested)
  }
})

const quoteSubtotal = computed(() => {
  return quotation.value.items.reduce((sum, line) => {
    return sum + resolveLineRate(line) * Number(line.qty || 0)
  }, 0)
})

function saveApiBase() {
  localStorage.setItem(STORAGE_KEY, apiBase.value)
  connectionMessage.value = 'API base URL saved.'
  connectionOk.value = true
}

function buildUrl(path, params = {}) {
  const url = new URL(path, apiBase.value)
  Object.entries(params).forEach(([key, value]) => {
    if (value !== undefined && value !== null && value !== '') {
      url.searchParams.set(key, value)
    }
  })
  return url.toString()
}

async function requestJson(path, params = {}, options = {}) {
  const response = await fetch(buildUrl(path, params), options)
  const data = await response.json().catch(() => ({}))
  if (!response.ok) {
    throw new Error(data.error || `Request failed with status ${response.status}`)
  }
  return data
}

function formatMoney(value) {
  const number = Number(value)
  if (!Number.isFinite(number)) return '-'
  return `${quotation.value.currency || 'KES'} ${new Intl.NumberFormat(undefined, {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  }).format(number)}`
}

function formatDate(value) {
  if (!value) return '-'
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return value
  return new Intl.DateTimeFormat(undefined, { day: '2-digit', month: 'short', year: 'numeric' }).format(date)
}

function firstValue(...values) {
  return values.find((value) => value !== undefined && value !== null && value !== '')
}

function firstArray(...values) {
  return values.find((value) => Array.isArray(value)) || []
}

function labelForTab(key) {
  return tabs.find((tab) => tab.key === key)?.label?.replace(/s$/, '') || 'Record'
}

function initials(value) {
  const words = String(value || 'NA').trim().split(/\s+/).slice(0, 2)
  return words.map((word) => word[0]?.toUpperCase() || '').join('') || 'NA'
}

function productLetters(value) {
  const cleanWords = String(value || 'Item')
    .replace(/[^\w\s]/g, ' ')
    .split(/\s+/)
    .filter((word) => /[a-zA-Z]/.test(word))

  if (cleanWords.length === 0) return 'IT'
  if (cleanWords.length === 1) return cleanWords[0].slice(0, 2).toUpperCase()
  return cleanWords.slice(0, 2).map((word) => word[0].toUpperCase()).join('')
}

function avatarHue(value) {
  const text = String(value || '')
  let total = 0
  for (let index = 0; index < text.length; index += 1) total += text.charCodeAt(index)
  return `${total % 360}deg`
}

function setActiveTab(tab) {
  activeTab.value = tab
  selectedDetail.value = null
  selectedResultKey.value = ''
  searchPage.value = 1
  runSearch()
}

async function testConnection() {
  connectionMessage.value = ''
  try {
    const data = await requestJson('/health')
    connectionMessage.value = `Connected successfully. API status: ${data.status}`
    connectionOk.value = true
  } catch (error) {
    connectionMessage.value = error.message
    connectionOk.value = false
  }
}

async function refreshData() {
  await Promise.allSettled([testConnection(), runSearch(), searchQuoteCatalog()])
}

function transformResult(tab, row) {
  if (tab === 'customers') {
    return {
      ...row,
      _key: row.customer_id || row.customer_name,
      _title: row.customer_name || 'Unnamed customer',
      _typeLabel: 'Customer',
      _subtitle: row.phone || row.primary_phone_number || `Customer ID: ${row.customer_id || '-'}`,
      _contact: row.email || row.email_id || '',
      _meta: [
        { label: 'Last purchase', value: row.last_item_name || row.recent_item || '-' },
        { label: 'Total purchases', value: formatMoney(row.total_amount ?? row.total_spent) },
        { label: 'Items purchased', value: row.item_count ?? 0 },
        { label: 'Last order date', value: formatDate(row.last_order_date) }
      ]
    }
  }

  if (tab === 'items') {
    return {
      ...row,
      _key: row.item_id || row.item_name,
      _title: row.item_name || 'Unnamed item',
      _typeLabel: 'Item',
      _subtitle: `Item ID: ${row.item_id || '-'}`,
      _contact: '',
      _meta: [
        { label: 'Qty', value: row.total_qty ?? 0 },
        { label: 'Avg Rate', value: formatMoney(row.avg_rate) },
        { label: 'Purchases', value: row.purchase_count ?? 0 }
      ]
    }
  }

  if (tab === 'quote/catalog') {
    return {
      ...row,
      _key: row.item_id || row.item_name,
      _title: row.item_name || 'Catalog item',
      _typeLabel: 'Quote Item',
      _subtitle: `Recent ${formatMoney(row.most_recent_rate)} - Avg ${formatMoney(row.average_rate)}`,
      _contact: '',
      _meta: [
        { label: 'Min', value: formatMoney(row.minimum_rate) },
        { label: 'Max', value: formatMoney(row.maximum_rate) },
        { label: 'Distinct rates', value: row.distinct_rates ?? 0 }
      ]
    }
  }

  if (tab === 'contacts') {
    return {
      ...row,
      _key: row.contact_id || row.contact_name,
      _title: row.contact_name || 'Contact',
      _typeLabel: 'Contact',
      _subtitle: row.primary_phone_number || 'No primary phone',
      _contact: row.email || row.email_id || '',
      _meta: [
        { label: 'Phones', value: row.phone_count ?? 0 },
        { label: 'Accounts', value: row.account_count ?? 0 }
      ]
    }
  }

  if (tab === 'accounts') {
    return {
      ...row,
      _key: row.account_id || row.account_name,
      _title: row.account_name || 'Account',
      _typeLabel: 'Account',
      _subtitle: `Account ID: ${row.account_id || '-'}`,
      _contact: '',
      _meta: [{ label: 'Contacts', value: row.contact_count ?? 0 }]
    }
  }

  return {
    ...row,
    _key: row.phone_id || row.phone_number,
    _title: row.phone_number || 'Phone',
    _typeLabel: 'Phone',
    _subtitle: `Phone ID: ${row.phone_id || '-'}`,
    _contact: '',
    _meta: []
  }
}

async function runSearch() {
  searchLoading.value = true
  searchError.value = ''
  try {
    const data = await requestJson(`/api/${activeTab.value}`, {
      search: searchQuery.value,
      limit: searchLimit.value
    })
    const rows = Array.isArray(data.data) ? data.data : []
    searchResults.value = rows.map((row) => transformResult(activeTab.value, row))
    searchPage.value = 1
  } catch (error) {
    searchResults.value = []
    searchError.value = error.message
  } finally {
    searchLoading.value = false
  }
}

async function openResult(result) {
  detailLoading.value = true
  detailError.value = ''
  selectedDetail.value = null
  selectedResultKey.value = result._key
  selectedDetailTitle.value = result._title
  selectedDetailType.value = activeTab.value

  try {
    let data = result
    if (activeTab.value === 'customers') {
      data = await requestJson(`/api/customers/${result.customer_id}/summary`)
      crossSellCustomer.value = result.customer_name || result._title
      lookupCrossSell()
    } else if (activeTab.value === 'items') {
      data = await requestJson(`/api/items/${result.item_id}/summary`)
      pricingForm.value.item_name = result.item_name || result._title
    } else if (activeTab.value === 'quote/catalog') {
      data = await requestJson(`/api/quote/items/${result.item_id}`)
      pricingForm.value.item_name = result.item_name || result._title
    } else if (activeTab.value === 'contacts') {
      data = await requestJson(`/api/contacts/${result.contact_id}`)
    } else if (activeTab.value === 'accounts') {
      data = await requestJson(`/api/accounts/${result.account_id}`)
    }
    selectedDetail.value = data
  } catch (error) {
    detailError.value = error.message
  } finally {
    detailLoading.value = false
  }
}

async function lookupPricing() {
  pricingLoading.value = true
  pricingError.value = ''
  pricingResult.value = null
  try {
    pricingResult.value = await requestJson('/api/pricing', pricingForm.value)
  } catch (error) {
    pricingError.value = error.message
  } finally {
    pricingLoading.value = false
  }
}

async function lookupCrossSell() {
  if (!crossSellCustomer.value) return
  crossSellLoading.value = true
  crossSellError.value = ''
  crossSellResult.value = null
  try {
    crossSellResult.value = await requestJson('/api/cross-sell', {
      customer_name: crossSellCustomer.value,
      limit: 10
    })
  } catch (error) {
    crossSellError.value = error.message
  } finally {
    crossSellLoading.value = false
  }
}

async function searchQuoteCatalog() {
  quoteCatalogLoading.value = true
  quoteCatalogError.value = ''
  quoteCatalog.value = []
  try {
    const data = await requestJson('/api/quote/catalog', {
      search: quoteSearch.value,
      limit: 12
    })
    quoteCatalog.value = Array.isArray(data.data) ? data.data : []
    quoteCatalogPage.value = 1
  } catch (error) {
    quoteCatalogError.value = error.message
  } finally {
    quoteCatalogLoading.value = false
  }
}

function addQuoteLine(item) {
  const exists = quotation.value.items.find((line) => line.item_name === item.item_name)
  if (exists) {
    exists.qty += 1
    return
  }
  quotation.value.items.push({
    item_name: item.item_name,
    qty: 1,
    pricing_strategy: 'most_recent',
    unit_rate: item.most_recent_rate ?? item.rate ?? null,
    minimum_rate: item.minimum_rate,
    maximum_rate: item.maximum_rate,
    average_rate: item.average_rate,
    most_common_rate: item.most_common_rate,
    most_recent_rate: item.most_recent_rate
  })
}

function addPricingToQuote() {
  if (!pricingForm.value.item_name && !pricingResult.value?.item_name) return
  addQuoteLine({
    item_name: pricingResult.value?.item_name || pricingForm.value.item_name,
    most_recent_rate: firstValue(pricingResult.value?.most_recent_rate, pricingResult.value?.last_price, pricingResult.value?.rate),
    average_rate: firstValue(pricingResult.value?.average_rate, pricingResult.value?.average_price),
    minimum_rate: pricingResult.value?.minimum_rate,
    maximum_rate: pricingResult.value?.maximum_rate,
    most_common_rate: pricingResult.value?.most_common_rate
  })
}

function removeQuoteLine(index) {
  quotation.value.items.splice(index, 1)
}

function decrementQty(line) {
  line.qty = Math.max(1, Number(line.qty || 1) - 1)
}

function resolveLineRate(line) {
  if (line.pricing_strategy === 'manual') return Number(line.unit_rate || 0)
  const fieldMap = {
    minimum: 'minimum_rate',
    average: 'average_rate',
    most_common: 'most_common_rate',
    most_recent: 'most_recent_rate',
    maximum: 'maximum_rate'
  }
  return Number(line[fieldMap[line.pricing_strategy]] ?? line.unit_rate ?? 0)
}

function resetQuote() {
  quotation.value = { customer_name: '', currency: 'KES', notes: '', items: [] }
  quotationResult.value = null
  quotationError.value = ''
}

async function generateQuotation() {
  quotationLoading.value = true
  quotationError.value = ''
  quotationResult.value = null
  try {
    const payload = {
      customer_name: quotation.value.customer_name,
      currency: quotation.value.currency,
      notes: quotation.value.notes,
      items: quotation.value.items.map((line) => ({
        item_name: line.item_name,
        qty: line.qty,
        pricing_strategy: line.pricing_strategy,
        unit_rate: line.pricing_strategy === 'manual' ? line.unit_rate : undefined
      }))
    }
    quotationResult.value = await requestJson('/api/quotations/preview', {}, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })
  } catch (error) {
    quotationError.value = error.message
  } finally {
    quotationLoading.value = false
  }
}

function focusSection(section) {
  const id = {
    search: 'search-section',
    pricing: 'pricing-section',
    quotation: 'quotation-section'
  }[section]
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

onMounted(() => {
  refreshData()
})
</script>
