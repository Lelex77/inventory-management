<template>
  <div class="page-content">
    <div class="page-header">
      <h2>Restocking</h2>
      <p class="page-subtitle">Budget-aware restock recommendations based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error-message">{{ error }}</div>
    <template v-else>
      <!-- Budget card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Budget</h3>
        </div>
        <div class="card-body">
          <div class="budget-amount">{{ formatCurrency(budget) }}</div>
          <input
            type="range"
            min="0"
            max="500000"
            step="5000"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="slider-labels">
            <span>$0</span>
            <span>$500,000</span>
          </div>
          <div class="budget-counter">
            {{ selectedItems.length }} of {{ recommendations.length }} items within budget
          </div>
        </div>
      </div>

      <!-- Recommendations table card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
        </div>
        <div class="card-body">
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th>Priority</th>
                  <th>SKU</th>
                  <th>Item</th>
                  <th>Forecasted Qty</th>
                  <th>Unit Cost</th>
                  <th>Total Cost</th>
                  <th>Status</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="(item, index) in recommendations"
                  :key="item.item_sku"
                  :style="item.selected ? {} : { opacity: 0.45 }"
                >
                  <td>{{ index + 1 }}</td>
                  <td>{{ item.item_sku }}</td>
                  <td>{{ item.item_name }}</td>
                  <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                  <td>{{ formatCurrency(item.unit_cost) }}</td>
                  <td>{{ formatCurrency(item.totalCost) }}</td>
                  <td>
                    <span v-if="item.selected" class="badge success">Recommended</span>
                    <span v-else class="badge">Over budget</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Summary and action row -->
          <div class="summary-row">
            <span class="summary-text">
              {{ selectedItems.length }} items &middot;
              Total: {{ formatCurrency(totalCost) }} &middot;
              Budget remaining: {{ formatCurrency(budgetRemaining) }}
            </span>
            <button
              class="btn btn-primary"
              :disabled="selectedItems.length === 0 || submitting"
              @click="placeOrder"
            >
              {{ submitting ? 'Submitting...' : 'Place Order' }}
            </button>
          </div>

          <!-- Success banner -->
          <div v-if="submittedOrderNumber" class="success-banner">
            Order submitted successfully &mdash; {{ submittedOrderNumber }}
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api.js'

export default {
  name: 'Restocking',
  setup() {
    const forecasts = ref([])
    const loading = ref(true)
    const error = ref(null)
    const budget = ref(50000)
    const submitting = ref(false)
    const submittedOrderNumber = ref(null)

    const loadForecasts = async () => {
      try {
        loading.value = true
        error.value = null
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts'
      } finally {
        loading.value = false
      }
    }

    // Sort increasing-trend items by gap (forecasted vs current demand) descending
    const sortedIncreasing = computed(() =>
      forecasts.value
        .filter(f => f.trend === 'increasing')
        .map(f => ({ ...f, totalCost: f.unit_cost * f.forecasted_demand }))
        .sort((a, b) => {
          const gapA = (a.forecasted_demand - a.current_demand) / a.current_demand
          const gapB = (b.forecasted_demand - b.current_demand) / b.current_demand
          return gapB - gapA
        })
    )

    // Greedily select items that fit within the remaining budget
    const recommendations = computed(() => {
      let remaining = budget.value
      return sortedIncreasing.value.map(item => {
        const fits = item.totalCost <= remaining
        if (fits) remaining -= item.totalCost
        return { ...item, selected: fits }
      })
    })

    const selectedItems = computed(() => recommendations.value.filter(r => r.selected))
    const totalCost = computed(() => selectedItems.value.reduce((sum, r) => sum + r.totalCost, 0))
    const budgetRemaining = computed(() => budget.value - totalCost.value)

    const placeOrder = async () => {
      submitting.value = true
      try {
        const items = selectedItems.value.map(r => ({
          sku: r.item_sku,
          name: r.item_name,
          quantity: r.forecasted_demand,
          unit_price: r.unit_cost
        }))
        const order = await api.submitRestockingOrder(items)
        submittedOrderNumber.value = order.order_number
      } catch (err) {
        error.value = 'Failed to submit order'
      } finally {
        submitting.value = false
      }
    }

    const formatCurrency = (val) =>
      val.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })

    onMounted(loadForecasts)

    return {
      forecasts,
      loading,
      error,
      budget,
      submitting,
      submittedOrderNumber,
      recommendations,
      selectedItems,
      totalCost,
      budgetRemaining,
      placeOrder,
      formatCurrency
    }
  }
}
</script>

<style scoped>
.page-content {
  padding: 0;
}

.page-subtitle {
  color: #64748b;
  font-size: 0.938rem;
  margin-top: 0.375rem;
}

.card-body {
  padding: 1rem 0 0;
}

.error-message {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}

.budget-slider {
  width: 100%;
  accent-color: #3b82f6;
  cursor: pointer;
}

.budget-amount {
  font-size: 36px;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 12px;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: #64748b;
  margin-top: 4px;
}

.budget-counter {
  margin-top: 12px;
  font-size: 13px;
  color: #64748b;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0 0;
}

.summary-text {
  font-size: 13px;
  color: #64748b;
}

.btn {
  padding: 0.5rem 1.25rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  border: none;
  transition: background 0.2s ease;
}

.btn-primary {
  background: #2563eb;
  color: #ffffff;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #93c5fd;
  cursor: not-allowed;
}

.success-banner {
  margin-top: 16px;
  padding: 12px 16px;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 6px;
  color: #065f46;
  font-size: 13px;
  font-weight: 500;
}
</style>
