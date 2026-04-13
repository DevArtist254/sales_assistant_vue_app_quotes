<template>
  <div class="app-shell">
    <header class="hero">
      <div>
        <p class="eyebrow">Sales Assistant Frontend</p>
        <h1>Search your data, check pricing, and build quotations from one workspace.</h1>
        <p class="subtitle">
          This version adds quotation creation powered by the third sheet of your workbook: Item Rate Summary.
        </p>
      </div>
      <div class="hero-card">
        <label class="field-label">API Base URL</label>
        <div class="row gap-sm wrap">
          <input v-model="apiBase" class="input" placeholder="http://localhost:3000" />
          <button class="button" @click="saveApiBase">Save</button>
          <button class="button button-light" @click="testConnection">Test connection</button>
        </div>
        <p class="hint">Current target: <strong>{{ apiBase }}</strong></p>
        <p v-if="connectionMessage" :class="['status', connectionOk ? 'status-ok' : 'status-error']">
          {{ connectionMessage }}
        </p>
      </div>
    </header>

    <main class="dashboard-grid">
      <section class="panel panel-large">
        <div class="row between wrap">
          <div>
            <h2>Unified search</h2>
            <p class="muted">Search across the endpoint type you choose.</p>
          </div>
          <div class="tabs wrap">
            <button
              v-for="tab in tabs"
              :key="tab.key"
              :class="['tab', activeTab === tab.key ? 'tab-active' : '']"
              @click="activeTab = tab.key"
            >
              {{ tab.label }}
            </button>
          </div>
        </div>

        <div class="row gap wrap top-space">
          <input
            v-model="searchQuery"
            class="input input-grow"
            placeholder="Start typing to search"
            @keyup.enter="runSearch"
          />
          <input v-model.number="searchLimit" type="number" min="1" max="100" class="input input-small" />
          <button class="button" @click="runSearch">Search</button>
        </div>

        <p class="hint top-space-sm">Selected endpoint: <strong>{{ endpointLabel }}</strong></p>

        <div v-if="searchLoading" class="empty-state">Searching...</div>
        <div v-else-if="searchError" class="empty-state error-box">{{ searchError }}</div>
        <div v-else-if="searchResults.length === 0" class="empty-state">
          No results yet. Search customers, items, quote catalog, contacts, accounts, or phones.
        </div>
        <div v-else class="result-list top-space">
          <article
            v-for="result in searchResults"
            :key="result._key"
            class="result-card"
            @click="openResult(result)"
          >
            <div class="row between gap-sm">
              <div>
                <h3>{{ result._title }}</h3>
                <p class="muted small-text">{{ result._subtitle }}</p>
              </div>
              <span class="pill">{{ activeTab }}</span>
            </div>
            <div class="meta-grid top-space-sm">
              <div v-for="entry in result._meta" :key="entry.label" class="meta-box">
                <span class="meta-label">{{ entry.label }}</span>
                <strong>{{ entry.value }}</strong>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section class="panel">
        <h2>Details</h2>
        <p class="muted">Click a result to load full details.</p>
        <div v-if="detailLoading" class="empty-state">Loading details...</div>
        <div v-else-if="detailError" class="empty-state error-box">{{ detailError }}</div>
        <div v-else-if="!selectedDetail" class="empty-state">No record selected.</div>
        <div v-else>
          <div class="detail-header">
            <h3>{{ selectedDetailTitle }}</h3>
            <p class="muted small-text">{{ selectedDetailType }}</p>
          </div>
          <pre class="json-viewer">{{ prettyDetail }}</pre>
        </div>
      </section>

      <section class="panel">
        <h2>Pricing lookup</h2>
        <p class="muted">Find customer-specific and general item pricing.</p>
        <div class="stack top-space-sm">
          <input v-model="pricingForm.customer_name" class="input" placeholder="Customer name" />
          <input v-model="pricingForm.item_name" class="input" placeholder="Item name" />
          <button class="button" @click="lookupPricing">Check pricing</button>
        </div>
        <div v-if="pricingLoading" class="empty-state top-space">Loading pricing...</div>
        <div v-else-if="pricingError" class="empty-state error-box top-space">{{ pricingError }}</div>
        <pre v-else-if="pricingResult" class="json-viewer top-space">{{ JSON.stringify(pricingResult, null, 2) }}</pre>
      </section>

      <section class="panel">
        <h2>Cross-sell suggestions</h2>
        <p class="muted">Generate recommendations from a customer’s purchase pattern.</p>
        <div class="stack top-space-sm">
          <input v-model="crossSellCustomer" class="input" placeholder="Customer name" />
          <button class="button" @click="lookupCrossSell">Get recommendations</button>
        </div>
        <div v-if="crossSellLoading" class="empty-state top-space">Loading recommendations...</div>
        <div v-else-if="crossSellError" class="empty-state error-box top-space">{{ crossSellError }}</div>
        <pre v-else-if="crossSellResult" class="json-viewer top-space">{{ JSON.stringify(crossSellResult, null, 2) }}</pre>
      </section>

      <section class="panel panel-span-full">
        <div class="row between wrap gap">
          <div>
            <h2>Quotation builder</h2>
            <p class="muted">Powered by the third sheet. Search items, add lines, choose pricing strategy, then generate a quotation preview.</p>
          </div>
          <div class="row gap-sm wrap right-actions">
            <button class="button button-light" @click="resetQuote">Clear</button>
            <button class="button" @click="generateQuotation">Generate quotation</button>
          </div>
        </div>

        <div class="quote-toolbar top-space">
          <input v-model="quotation.customer_name" class="input" placeholder="Customer name" />
          <input v-model="quotation.currency" class="input input-small-wide" placeholder="KES" />
          <input v-model="quotation.notes" class="input input-grow" placeholder="Notes for this quotation" />
        </div>

        <div class="quote-add-box top-space">
          <div class="row gap wrap">
            <input
              v-model="quoteSearch"
              class="input input-grow"
              placeholder="Search item from Item Rate Summary"
              @keyup.enter="searchQuoteCatalog"
            />
            <button class="button" @click="searchQuoteCatalog">Find item</button>
          </div>

          <div v-if="quoteCatalogLoading" class="empty-state top-space">Searching quote catalog...</div>
          <div v-else-if="quoteCatalogError" class="empty-state error-box top-space">{{ quoteCatalogError }}</div>
          <div v-else-if="quoteCatalog.length > 0" class="quote-catalog top-space">
            <article v-for="item in quoteCatalog" :key="item.item_id" class="quote-catalog-card">
              <div>
                <strong>{{ item.item_name }}</strong>
                <p class="muted small-text">Recent: {{ formatCurrency(item.most_recent_rate) }} · Avg: {{ formatCurrency(item.average_rate) }}</p>
              </div>
              <button class="button button-light" @click="addQuoteLine(item)">Add</button>
            </article>
          </div>
        </div>

        <div v-if="quotation.items.length === 0" class="empty-state top-space">No quotation lines added yet.</div>
        <div v-else class="table-wrap top-space">
          <table class="quote-table">
            <thead>
              <tr>
                <th>Item</th>
                <th>Qty</th>
                <th>Pricing Strategy</th>
                <th>Manual Rate</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(line, index) in quotation.items" :key="`${line.item_name}-${index}`">
                <td>
                  <div class="cell-title">{{ line.item_name }}</div>
                  <div class="small-text muted">Recent {{ formatCurrency(line.most_recent_rate) }} · Min {{ formatCurrency(line.minimum_rate) }} · Max {{ formatCurrency(line.maximum_rate) }}</div>
                </td>
                <td><input v-model.number="line.qty" type="number" min="1" class="input table-input" /></td>
                <td>
                  <select v-model="line.pricing_strategy" class="input table-input">
                    <option value="minimum">Minimum</option>
                    <option value="average">Average</option>
                    <option value="most_common">Most Common</option>
                    <option value="most_recent">Most Recent</option>
                    <option value="maximum">Maximum</option>
                    <option value="manual">Manual</option>
                  </select>
                </td>
                <td>
                  <input
                    v-model.number="line.unit_rate"
                    type="number"
                    min="0"
                    step="0.01"
                    class="input table-input"
                    :disabled="line.pricing_strategy !== 'manual'"
                    placeholder="Only for manual"
                  />
                </td>
                <td><button class="button button-light button-small" @click="removeQuoteLine(index)">Remove</button></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="quotationLoading" class="empty-state top-space">Generating quotation...</div>
        <div v-else-if="quotationError" class="empty-state error-box top-space">{{ quotationError }}</div>
        <div v-else-if="quotationResult" class="top-space quote-preview">
          <div class="summary-strip">
            <div class="summary-card">
              <span class="meta-label">Reference</span>
              <strong>{{ quotationResult.quotation_reference }}</strong>
            </div>
            <div class="summary-card">
              <span class="meta-label">Subtotal</span>
              <strong>{{ formatCurrency(quotationResult.subtotal) }}</strong>
            </div>
            <div class="summary-card">
              <span class="meta-label">Lines</span>
              <strong>{{ quotationResult.line_count }}</strong>
            </div>
          </div>

          <div class="table-wrap top-space-sm">
            <table class="quote-table">
              <thead>
                <tr>
                  <th>#</th>
                  <th>Item</th>
                  <th>Qty</th>
                  <th>Rate</th>
                  <th>Total</th>
                  <th>Source</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="line in quotationResult.lines" :key="line.line_no">
                  <td>{{ line.line_no }}</td>
                  <td>{{ line.item_name }}</td>
                  <td>{{ line.qty }}</td>
                  <td>{{ formatCurrency(line.unit_rate) }}</td>
                  <td>{{ formatCurrency(line.line_total) }}</td>
                  <td>{{ line.pricing_strategy }}</td>
                </tr>
              </tbody>
            </table>
          </div>

          <pre class="json-viewer top-space-sm">{{ JSON.stringify(quotationResult, null, 2) }}</pre>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'

const DEFAULT_API_BASE = 'http://localhost:3000'
const STORAGE_KEY = 'sales-assistant-api-base'

const tabs = [
  { key: 'customers', label: 'Customers' },
  { key: 'items', label: 'Items' },
  { key: 'quote/catalog', label: 'Quote Catalog' },
  { key: 'contacts', label: 'Contacts' },
  { key: 'accounts', label: 'Accounts' },
  { key: 'phones', label: 'Phones' }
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

const quotation = ref({
  customer_name: '',
  currency: 'KES',
  notes: '',
  items: []
})
const quotationLoading = ref(false)
const quotationError = ref('')
const quotationResult = ref(null)

const endpointLabel = computed(() => `/api/${activeTab.value}`)
const prettyDetail = computed(() => JSON.stringify(selectedDetail.value, null, 2))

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

function formatCurrency(value) {
  const number = Number(value)
  if (!Number.isFinite(number)) return '-'
  return new Intl.NumberFormat(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(number)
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

function transformResult(tab, row) {
  if (tab === 'customers') {
    return {
      ...row,
      _key: row.customer_id,
      _title: row.customer_name,
      _subtitle: `Customer ID: ${row.customer_id}`,
      _meta: [{ label: 'Items', value: row.item_count ?? 0 }]
    }
  }

  if (tab === 'items') {
    return {
      ...row,
      _key: row.item_id,
      _title: row.item_name,
      _subtitle: `Item ID: ${row.item_id}`,
      _meta: [
        { label: 'Qty', value: row.total_qty ?? 0 },
        { label: 'Avg Rate', value: row.avg_rate ?? 0 },
        { label: 'Purchases', value: row.purchase_count ?? 0 }
      ]
    }
  }

  if (tab === 'quote/catalog') {
    return {
      ...row,
      _key: row.item_id,
      _title: row.item_name,
      _subtitle: `Recent ${formatCurrency(row.most_recent_rate)} · Avg ${formatCurrency(row.average_rate)}`,
      _meta: [
        { label: 'Min', value: formatCurrency(row.minimum_rate) },
        { label: 'Max', value: formatCurrency(row.maximum_rate) },
        { label: 'Distinct', value: row.distinct_rates ?? 0 }
      ]
    }
  }

  if (tab === 'contacts') {
    return {
      ...row,
      _key: row.contact_id,
      _title: row.contact_name,
      _subtitle: row.primary_phone_number || 'No primary phone',
      _meta: [
        { label: 'Phones', value: row.phone_count ?? 0 },
        { label: 'Accounts', value: row.account_count ?? 0 }
      ]
    }
  }

  if (tab === 'accounts') {
    return {
      ...row,
      _key: row.account_id,
      _title: row.account_name,
      _subtitle: `Account ID: ${row.account_id}`,
      _meta: [{ label: 'Contacts', value: row.contact_count ?? 0 }]
    }
  }

  return {
    ...row,
    _key: row.phone_id,
    _title: row.phone_number,
    _subtitle: `Phone ID: ${row.phone_id}`,
    _meta: []
  }
}

async function runSearch() {
  searchLoading.value = true
  searchError.value = ''
  selectedDetail.value = null
  try {
    const data = await requestJson(`/api/${activeTab.value}`, {
      search: searchQuery.value,
      limit: searchLimit.value
    })
    const rows = Array.isArray(data.data) ? data.data : []
    searchResults.value = rows.map((row) => transformResult(activeTab.value, row))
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
  selectedDetailTitle.value = result._title
  selectedDetailType.value = activeTab.value

  try {
    let data = result
    if (activeTab.value === 'customers') {
      data = await requestJson(`/api/customers/${result.customer_id}/summary`)
    } else if (activeTab.value === 'items') {
      data = await requestJson(`/api/items/${result.item_id}/summary`)
    } else if (activeTab.value === 'quote/catalog') {
      data = await requestJson(`/api/quote/items/${result.item_id}`)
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
    unit_rate: null,
    minimum_rate: item.minimum_rate,
    maximum_rate: item.maximum_rate,
    average_rate: item.average_rate,
    most_common_rate: item.most_common_rate,
    most_recent_rate: item.most_recent_rate
  })
}

function removeQuoteLine(index) {
  quotation.value.items.splice(index, 1)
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

onMounted(() => {
  testConnection()
  runSearch()
  searchQuoteCatalog()
})
</script>
