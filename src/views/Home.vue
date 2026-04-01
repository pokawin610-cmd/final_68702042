<template>
  <div class="container my-5">
    <div class="d-flex justify-content-center align-items-center vh-100">
      <div class="card shadow p-4" style="width: 400px; border-radius: 15px;">
        
        <h3 class="text-center mb-4">เพิ่มข้อมูลสินค้า</h3>

        <form @submit.prevent="addproduct">

          <div class="mb-3">
            <label class="form-label">ชื่อ</label>
            <input type="text" class="form-control"
              v-model="form.name" placeholder="ชื่อ" required>
          </div>

          <div class="mb-3">
            <label class="form-label">ราคา</label>
            <input type="text" class="form-control"
              v-model="form.price" placeholder="ราคา" required>
          </div>

          <div class="mb-3">
            <label class="form-label">รายละเอียด</label>
            <input type="text" class="form-control"
              v-model="form.description" placeholder="รายละเอียด" required>
          </div>

          <div class="mb-3">
            <label class="form-label">จำนวน</label>
            <input type="text" class="form-control"
              v-model="form.num" placeholder="จำนวน" required>
          </div>

          <button type="submit" class="btn btn-primary w-100">
            บันทึก
          </button>

        </form>

        <!-- แสดงผล -->
        <div v-if="message" class="alert mt-3"
             :class="status === 'success' ? 'alert-success' : 'alert-danger'">
          {{ message }}
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: {
        name: '',
        price: '',
        description: '',
        num: ''
      },
      message: '',
      status: ''
    }
  },
  methods: {
    async addproduct() {
      try {
        const res = await fetch('http://localhost/vue_final_68702042/php_api/add_product.php', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(this.form)
        });

        const result = await res.json();

        this.message = result.message;
        this.status = result.status;

        // เคลียร์ฟอร์ม
        if (result.status === 'success') {
          this.form = {
            name: '',
            price: '',
            description: '',
            num: '',
          };
        }

      } catch (error) {
        this.message = 'เชื่อมต่อ API ไม่สำเร็จ';
        this.status = 'error';
      }
    }
  }
}
</script>