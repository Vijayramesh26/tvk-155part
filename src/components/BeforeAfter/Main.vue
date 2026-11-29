<template>
  <v-container class="pa-0 ba-creator">
    <v-row no-gutters class="creator-row">
      <!-- Sidebar Controls -->
      <v-col cols="12" md="4" class="pa-4 controls-panel">
        <div class="official-header mb-4">
          <div class="d-flex align-center justify-space-between mb-1">
            <div class="header-text-group">
              <h1 class="party-name text-h6 font-weight-black color-maroon mb-0">
                தமிழக வெற்றிக் கழகம்
              </h1>
              <div class="party-slogan text-caption color-gold font-weight-bold italic">
                முன் / பின் பணி அறிக்கை உருவாக்குநர்
              </div>
            </div>
            <v-avatar size="50" class="elevation-2 border-gold">
              <v-img :src="logoPremium"></v-img>
            </v-avatar>
          </div>
          <v-divider class="my-1" color="#800000"></v-divider>
        </div>

        <!-- Photos -->
        <div class="settings-group mb-4">
          <div class="section-title mb-3">
            <v-icon color="#800000" size="small" class="mr-2">mdi-compare</v-icon>
            புகைப்படங்கள் / Photos
          </div>
          <v-card variant="flat" border class="pa-4 bg-white rounded-lg">
            <v-row dense>
              <v-col cols="12">
                <div class="field-label mb-1">முன் / Before Photo</div>
                <v-file-input
                  v-model="beforeFile"
                  variant="outlined"
                  accept="image/*"
                  density="compact"
                  prepend-icon=""
                  prepend-inner-icon="mdi-camera"
                  placeholder="Upload Before Photo"
                  class="neat-field"
                  hide-details
                  @update:model-value="onBeforeChange"
                ></v-file-input>
              </v-col>
              <v-col cols="12" class="mt-3">
                <div class="field-label mb-1">பின் / After Photo</div>
                <v-file-input
                  v-model="afterFile"
                  variant="outlined"
                  accept="image/*"
                  density="compact"
                  prepend-icon=""
                  prepend-inner-icon="mdi-camera"
                  placeholder="Upload After Photo"
                  class="neat-field"
                  hide-details
                  @update:model-value="onAfterChange"
                ></v-file-input>
              </v-col>
            </v-row>
          </v-card>
        </div>

        <!-- Details -->
        <div class="content-group mb-4">
          <div class="section-title mb-3">
            <v-icon color="#800000" size="small" class="mr-2">mdi-fountain-pen-tip</v-icon>
            விவரங்கள் / Details
          </div>
          <v-card variant="flat" border class="pa-4 bg-white rounded-lg">
            <v-row dense>
              <v-col cols="12">
                <div class="field-label mb-1">தலைப்பு / Headline</div>
                <v-text-field
                  v-model="title"
                  variant="outlined"
                  density="compact"
                  class="neat-field"
                  hide-details
                  @keydown.enter.prevent
                ></v-text-field>
              </v-col>

              <v-col cols="12" class="mt-3">
                <div class="field-label mb-1">துணைத் தலைப்பு / Tagline</div>
                <v-text-field
                  v-model="tagline"
                  variant="outlined"
                  density="compact"
                  class="neat-field"
                  hide-details
                  @keydown.enter.prevent
                ></v-text-field>
              </v-col>

              <v-col cols="6" class="mt-3">
                <div class="field-label mb-1">தேதி / Date</div>
                <v-text-field
                  v-model="date"
                  type="date"
                  variant="outlined"
                  density="compact"
                  class="neat-field"
                  hide-details
                  @keydown.enter.prevent
                ></v-text-field>
              </v-col>

              <v-col cols="6" class="mt-3">
                <div class="field-label mb-1">இடம் / Location</div>
                <v-text-field
                  v-model="location"
                  variant="outlined"
                  density="compact"
                  class="neat-field"
                  hide-details
                  @keydown.enter.prevent
                ></v-text-field>
              </v-col>

              <v-col cols="6" class="mt-3">
                <div class="field-label mb-1">புகார்தாரர் / Complainant</div>
                <v-text-field
                  v-model="complainantName"
                  variant="outlined"
                  density="compact"
                  class="neat-field"
                  hide-details
                  @keydown.enter.prevent
                ></v-text-field>
              </v-col>

              <v-col cols="6" class="mt-3">
                <div class="field-label mb-1">தொலைபேசி / Phone</div>
                <v-text-field
                  v-model="complainantPhone"
                  type="tel"
                  variant="outlined"
                  density="compact"
                  class="neat-field"
                  hide-details
                  @keydown.enter.prevent
                ></v-text-field>
              </v-col>

              <v-col cols="12" class="mt-3">
                <div class="field-label mb-1">விவரம் / Description</div>
                <v-textarea
                  v-model="description"
                  variant="outlined"
                  rows="3"
                  density="compact"
                  class="neat-field"
                  hide-details
                ></v-textarea>
              </v-col>
            </v-row>
          </v-card>
        </div>

        <v-btn
          color="#800000"
          block
          size="large"
          prepend-icon="mdi-file-download"
          class="elegant-btn rounded-xl color-white elevation-4"
          @click="download"
        >
          Download A4
        </v-btn>

        <div class="mt-auto pt-6 pb-2 text-center text-caption color-grey">
          TVK Digital Media Center • 2026
        </div>
      </v-col>

      <!-- Preview -->
      <v-col cols="12" md="8" class="preview-area">
        <div class="canvas-wrapper">
          <BeforeAfterCanvas
            ref="baCanvas"
            :before-url="beforeUrl"
            :after-url="afterUrl"
            :title="title"
            :tagline="tagline"
            :date="formattedDate"
            :location="location"
            :description="description"
            :complainant-name="complainantName"
            :complainant-phone="complainantPhone"
          />
        </div>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import BeforeAfterCanvas from "./Canvas.vue";
import logoPremium from "../../assets/tvk-logo-premium.png";

export default {
  name: "BeforeAfterCreator",
  components: { BeforeAfterCanvas },
  data: () => ({
    logoPremium,
    beforeFile: null,
    afterFile: null,
    beforeUrl: "",
    afterUrl: "",
    title: "புகார் பெற்றோம் தீர்வு கண்டோம்",
    tagline: "மக்கள் சேவையில் 155-வது வட்டம்",
    date: new Date().toISOString().substr(0, 10),
    location: "",
    complainantName: "",
    complainantPhone: "",
    description:
      "தமிழக வெற்றிக் கழகத்தின் சார்பாக 155-வது வட்டத்தில் மேற்கொள்ளப்பட்ட மக்கள் பணி.",
  }),
  computed: {
    formattedDate() {
      if (!this.date) return "";
      const parts = this.date.split("-");
      if (parts.length !== 3) return this.date;
      return `${parts[2]}-${parts[1]}-${parts[0]}`;
    },
  },
  methods: {
    async onBeforeChange() {
      this.beforeUrl = await this.fileToUrl(this.beforeFile);
    },
    async onAfterChange() {
      this.afterUrl = await this.fileToUrl(this.afterFile);
    },
    async fileToUrl(value) {
      const file = Array.isArray(value) ? value[0] : value;
      if (!file) return "";
      return new Promise((resolve) => {
        const reader = new FileReader();
        reader.onload = (e) => resolve(e.target.result);
        reader.readAsDataURL(file);
      });
    },
    download() {
      const dataUrl = this.$refs.baCanvas.exportAsImage();
      const link = document.createElement("a");
      link.download = `tvk-before-after-${this.formattedDate}.png`;
      link.href = dataUrl;
      link.click();
    },
  },
};
</script>

<style scoped>
.ba-creator {
  background: #f8f5f0;
}



.controls-panel {
  background: #fffcf9 !important;
  border-right: 1px solid #e8e4db;
  box-shadow: 10px 0 30px rgba(0, 0, 0, 0.03);
  display: flex;
  flex-direction: column;
}

.official-header {
  background: white;
  padding: 15px;
  border-radius: 12px;
  border: 1px solid #e8e4db;
}

.color-maroon {
  color: #800000;
}
.color-gold {
  color: #d4af37;
}
.color-white {
  color: white !important;
}
.italic {
  font-style: italic;
}

.section-title {
  font-size: 0.8rem;
  font-weight: 900;
  color: #800000;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  display: flex;
  align-items: center;
}

.field-label {
  font-size: 0.75rem;
  font-weight: 800;
  color: #800000;
  text-transform: uppercase;
}

.neat-field :deep(.v-field) {
  border-radius: 10px !important;
  background: white !important;
  transition: all 0.2s ease;
}

.neat-field :deep(.v-field--focused) {
  border-color: #800000 !important;
  box-shadow: 0 0 0 3px rgba(128, 0, 0, 0.1);
}

.ba-creator {
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.35);
}

.preview-area {
  background: #4a4a4a;
  padding: 24px;
}

.preview-area {
  display: flex;
  align-items: flex-start;
  justify-content: center;
}

.canvas-wrapper {
  width: 100%;
  max-width: 800px;
}

.elegant-btn {
  flex: 0 0 auto;
  font-weight: 800;
  letter-spacing: 1px;
}
</style>
