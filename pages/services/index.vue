<template>
  <div>
    <div class="breadcrumb ">
      <router-link to="/">Dashboard</router-link>
      <router-link to="/services" class="active">Services </router-link>
    </div>

    <medical-service :services="medicalservices"></medical-service>
  </div>
</template>
<script>
import { mapGetters } from "vuex";
import MedicalServiceComponent from "~/components/services/medical_service";
export default {
  components: {
    "medical-service": MedicalServiceComponent
  },
  data: () => ({
    dialog: false,
    search: "",
    sortDesc: false,
    editedIndex: -1,
    valid: true,
    headers: [
      { text: "ID", value: "id" },
      { text: "Name", value: "name" },
      { text: "Is Active", value: "isActive", sortable: false },
      { text: "Price", value: "price" },

      { text: "Service type", value: "serviceTypeName" },
      { text: "Actions", value: "actions", sortable: false }
    ],
    editedItem: {
      id: "",
      name: "",
      price: 0,
      medicalServiceType: 0,
      units: ""
    },
    defaultItem: {
      id: "",
      name: "",
      price: 0,
      medicalServiceType: 0,
      units: ""
    }
  }),
  methods: {
    handleClick: function(item) {
      this.$router.push("roles/" + item.id);
    },
    editItem(item) {
      this.fetch_measures();
      this.editedIndex = this.medicalservices.indexOf(item);
      this.editedItem.medicalServiceType = this.measures.find(
        x => x.symbol === item.medicalServiceType
      );
      this.editedItem = Object.assign({}, item);
      this.dialog = true;
    },
    close() {
      this.dialog = false;
      this.$nextTick(() => {
        this.editedItem = Object.assign({}, this.defaultItem);
        this.editedIndex = -1;
        this.request_data();
      });
    },
    request_data() {
      this.$store.dispatch("get_medical_services");
    },
    save() {
      if (this.editedIndex > -1) {
        console.log(this.editedItem);
        this.$store.dispatch("update_medical_service", this.editedItem);
      } else {
        delete this.editedItem.id;
        this.$store.dispatch("create_new_medical_service", this.editedItem);
      }
      this.close();
    }
  },
  created() {
    this.$store.dispatch("get_medical_services");
  },
  computed: {
    ...mapGetters({
      medicalservices: "medicalservices"
    }),
    formTitle() {
      return this.editedIndex === -1
        ? "label.titles.newservice"
        : "label.titles.editservice";
    }
  }
};
</script>
