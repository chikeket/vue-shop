<template>
  <div>
    <h3>{{ msg }}</h3>
    <form>
      <input type="file" @change="getFileInfo" />
    </form>
  </div>

  <table class="list">
    <thead>
      <tr>
        <th>상품번호</th>
        <th>상품명</th>
        <th>가격</th>
        <th>Category</th>
      </tr>
    </thead>
    <tbody>
      <tr :key="i" v-for="(elem, i) in prodList">
        <td>{{ elem.id }}</td>
        <td>{{ elem.product_name }}</td>
        <td>{{ elem.product_price }}</td>
        <td>
          {{ `${elem.category1} / ${elem.category2} / ${elem.category3}` }}
        </td>
      </tr>
    </tbody>
  </table>
</template>

<script>
import axios from "axios";
export default {
  data() {
    return {
      msg: "Api 테스트",
      prodList: [],
    };
  },
  methods: {
    getFileInfo(e) {
      // console.log(e);
      const file_name = e.target.files[0].name;
      const file = e.target.files[0]; // Stream -> text 변환

      let fr = new FileReader();
      fr.onload = (ev) => {
        let base64Txt = ev.target.result;
        // console.log(base64Txt.slice(base64Txt.indexOf(";base64") + 8));
        const data = base64Txt.slice(base64Txt.indexOf(";base64") + 8);
        axios({
          method: "post",
          url: "/upload/" + file_name,
          data: { param: data },
        })
          .then((result) => {
            console.log(result);
            this.prodList = result.data;
          })
          .catch((err) => console.error(err));
      };
      fr.readAsDataURL(file);
    },
  },
  mounted() {
    axios({ method: "post", url: "/api/productList", data: {} })
      .then((result) => {
        // console.log(result);
        this.prodList = result.data;
      })
      .catch((err) => console.error(err));
  },
};
</script>

<style>
.list {
  display: none;
}
</style>
