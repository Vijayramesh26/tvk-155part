<template>
  <div class="ba-canvas-container">
    <canvas
      ref="canvas"
      :width="width"
      :height="height"
      class="ba-canvas"
    ></canvas>
  </div>
</template>

<script>
import headerTemplate from "../../assets/header-banner.png";

export default {
  name: "BeforeAfterCanvas",
  props: {
    width: { type: Number, default: 2480 }, // A4 @ 300 DPI
    height: { type: Number, default: 3508 },
    beforeUrl: { type: String, default: "" },
    afterUrl: { type: String, default: "" },
    title: { type: String, default: "" },
    tagline: { type: String, default: "" },
    date: { type: String, default: "" },
    location: { type: String, default: "" },
    description: { type: String, default: "" },
    complainantName: { type: String, default: "" },
    complainantPhone: { type: String, default: "" },
  },
  data: () => ({
    ctx: null,
    isDrawing: false,
    pendingDraw: false,
  }),
  watch: {
    beforeUrl: "draw",
    afterUrl: "draw",
    title: "draw",
    tagline: "draw",
    date: "draw",
    location: "draw",
    description: "draw",
    complainantName: "draw",
    complainantPhone: "draw",
  },
  mounted() {
    this.ctx = this.$refs.canvas.getContext("2d");
    this.draw();
  },
  methods: {
    async draw() {
      if (!this.ctx) return;
      if (this.isDrawing) {
        this.pendingDraw = true;
        return;
      }
      this.isDrawing = true;

      try {
        await this.render();
      } catch (e) {
        console.error("Before/After render failed", e);
      }

      this.isDrawing = false;
      if (this.pendingDraw) {
        this.pendingDraw = false;
        this.draw();
      }
    },
    async render() {
      const ctx = this.ctx;
      const W = this.width;
      const H = this.height;
      const margin = 130;

      await document.fonts.load('bold 96px "Hind Madurai"');
      await document.fonts.load('italic 76px "Kavivanar"');

      ctx.fillStyle = "#FFFFFF";
      ctx.fillRect(0, 0, W, H);

      // 1. Header banner (full width) with the headline drawn in its cleared centre
      const headerImg = await this.loadImage(headerTemplate);
      const headerH = headerImg ? W * (headerImg.height / headerImg.width) : 0;
      if (headerImg) {
        ctx.drawImage(headerImg, 0, 0, W, headerH);
        // Cleared area in the source banner (1282x354): x 380–930, y 118–354
        const k = W / headerImg.width;
        // Party name: big, maroon with yellow outline
        this.drawHeaderTitle("தமிழக வெற்றிக் கழகம்", 655 * k, 110 * k, 205 * k, 540 * k, {
          maxLines: 1,
        });
        // Headline: smaller, white with a dark outline
        this.drawHeaderTitle(this.title, 655 * k, 205 * k, 292 * k, 500 * k, {
          maxSize: 80,
          fill: "#FFFFFF",
          stroke: "#5B1208",
        });
        this.drawTaglinePill(this.tagline, 655 * k, 296 * k, 50 * k, 470 * k);
      }

      // 2. Info band: date (left) | location (centre) | complainant (right)
      const bandTop = headerH;
      const bandH = 260;
      ctx.fillStyle = "#FBF6EA";
      ctx.fillRect(0, bandTop, W, bandH);
      ctx.fillStyle = "#D4AF37";
      ctx.fillRect(0, bandTop + bandH - 8, W, 8);

      const colW = (W - margin * 2) / 3;
      const labelY = bandTop + 80;
      const valueY = bandTop + 155;
      this.drawInfo("left", margin, labelY, valueY, colW, "தேதி / Date", this.date);
      this.drawInfo("center", W / 2, labelY, valueY, colW, "இடம் / Location", this.location);
      this.drawInfo(
        "right",
        W - margin,
        labelY,
        valueY,
        colW,
        "புகார்தாரர் / Complainant",
        this.complainantName,
        this.complainantPhone,
      );

      const y = bandTop + bandH + 50;

      // 4. Footer geometry: district strip (bottom) and yellow name band above it
      const stripH = 150;
      const nameH = 300;
      const nameTop = H - stripH - nameH;

      // 5. Description sits just above the name band
      const descFont = '500 56px "Hind Madurai", sans-serif';
      const descLineH = 76;
      const descW = W - margin * 2;
      ctx.font = descFont;
      const descLines = this.description ? this.wrapLines(this.description, descW) : [];
      const descH = descLines.length * descLineH;

      // 6. Photos fill the space between the header block and the footer block
      const photosTop = y + 40;
      const photosBottom = nameTop - 50 - descH - 40;
      const gap = 110;
      const frameW = (W - margin * 2 - gap) / 2;
      const frameH = Math.max(400, photosBottom - photosTop);

      await this.drawPhotoFrame(this.beforeUrl, margin, photosTop, frameW, frameH, "முன் / BEFORE");
      await this.drawPhotoFrame(
        this.afterUrl,
        margin + frameW + gap,
        photosTop,
        frameW,
        frameH,
        "பின் / AFTER",
      );
      this.drawArrow(W / 2, photosTop + frameH / 2);

      if (descLines.length) {
        ctx.textAlign = "center";
        ctx.font = descFont;
        ctx.fillStyle = "#1a1a1a";
        let dy = nameTop - 50 - descH + descLineH * 0.8;
        for (const line of descLines) {
          ctx.fillText(line, W / 2, dy);
          dy += descLineH;
        }
      }

      this.drawFooter(nameTop, nameH, stripH, W - margin);
    },
    drawFooter(nameTop, nameH, stripH, textRight) {
      const ctx = this.ctx;
      const W = this.width;
      const H = this.height;
      const slant = 140;
      const bandX = 150;

      // Brown accent stripe + yellow name band with a slanted left edge
      ctx.fillStyle = "#7A2E12";
      ctx.beginPath();
      ctx.moveTo(bandX - 70 + slant, nameTop);
      ctx.lineTo(bandX + slant, nameTop);
      ctx.lineTo(bandX, nameTop + nameH);
      ctx.lineTo(bandX - 70, nameTop + nameH);
      ctx.closePath();
      ctx.fill();

      const yellow = ctx.createLinearGradient(0, nameTop, 0, nameTop + nameH);
      yellow.addColorStop(0, "#FFF35C");
      yellow.addColorStop(1, "#F7DF1E");
      ctx.fillStyle = yellow;
      ctx.beginPath();
      ctx.moveTo(bandX + slant + 10, nameTop);
      ctx.lineTo(W, nameTop);
      ctx.lineTo(W, nameTop + nameH);
      ctx.lineTo(bandX + 10, nameTop + nameH);
      ctx.closePath();
      ctx.fill();

      // Line 1: இராமாபுரம் R.ஆகாஷ் D.EEE.,  (centred in the space left of the photo)
      const parts = [
        { text: "இராமாபுரம் ", font: 'italic 76px "Kavivanar", cursive', color: "#1E3A8A" },
        { text: "R.ஆகாஷ்", font: 'bold 150px "Hind Madurai", sans-serif', gradient: true },
        { text: " D.EEE.,", font: 'bold 48px "Hind Madurai", sans-serif', color: "#7A1414" },
      ];
      const widths = parts.map((p) => {
        ctx.font = p.font;
        return ctx.measureText(p.text).width;
      });
      const centre = (bandX + slant + textRight) / 2;
      let x = centre - widths.reduce((a, b) => a + b, 0) / 2;
      const line1Y = nameTop + 165;
      ctx.textAlign = "left";
      parts.forEach((p, i) => {
        ctx.font = p.font;
        ctx.fillStyle = p.gradient ? this.flagGradient(line1Y - 105, line1Y + 10) : p.color;
        ctx.fillText(p.text, x, line1Y);
        x += widths[i];
      });

      // Line 2: role
      ctx.textAlign = "center";
      ctx.font = 'bold 64px "Hind Madurai", sans-serif';
      ctx.fillStyle = "#1E3A8A";
      ctx.fillText("155வது வட்ட கழகச் செயலாளர்", centre, nameTop + 255);

      // District strip
      ctx.fillStyle = "#D4AF37";
      ctx.fillRect(0, H - stripH - 8, W, 8);
      ctx.fillStyle = "#5B1208";
      ctx.fillRect(0, H - stripH, W, stripH);
      ctx.fillStyle = "#FFE94D";
      ctx.textAlign = "center";
      this.fitText(
        "சென்னை கிழக்கு மாவட்டம் - மதுரவாயல் தெற்கு பகுதி-155வது வட்டம் இராமாபுரம்",
        W / 2,
        H - stripH / 2 + 26,
        W - 160,
        76,
        "bold",
      );
    },
    async drawPhotoFrame(url, x, y, w, h, label) {
      const ctx = this.ctx;
      const radius = 36;
      const border = 14;

      // Gold outer frame
      ctx.save();
      ctx.shadowColor = "rgba(0,0,0,0.25)";
      ctx.shadowBlur = 30;
      ctx.shadowOffsetY = 12;
      ctx.fillStyle = "#D4AF37";
      this.roundRect(x, y, w, h, radius);
      ctx.fill();
      ctx.restore();

      // Photo area (clipped)
      const ix = x + border;
      const iy = y + border;
      const iw = w - border * 2;
      const ih = h - border * 2;
      ctx.save();
      this.roundRect(ix, iy, iw, ih, radius - border / 2);
      ctx.clip();

      const img = url ? await this.loadImage(url) : null;
      if (img) {
        // Cover-fit: fill the frame, crop the overflow from the centre
        const scale = Math.max(iw / img.width, ih / img.height);
        const dw = img.width * scale;
        const dh = img.height * scale;
        ctx.drawImage(img, ix + (iw - dw) / 2, iy + (ih - dh) / 2, dw, dh);
      } else {
        ctx.fillStyle = "#F2EEE6";
        ctx.fillRect(ix, iy, iw, ih);
        ctx.fillStyle = "#9E8F7A";
        ctx.textAlign = "center";
        ctx.font = '500 56px "Hind Madurai", sans-serif';
        ctx.fillText("புகைப்படம் பதிவேற்றவும்", ix + iw / 2, iy + ih / 2);
        ctx.font = '500 44px "Hind Madurai", sans-serif';
        ctx.fillText("Upload photo", ix + iw / 2, iy + ih / 2 + 70);
      }
      ctx.restore();

      // Label ribbon at the top of the frame
      ctx.font = 'bold 60px "Hind Madurai", sans-serif';
      const labelW = ctx.measureText(label).width + 100;
      const labelH = 100;
      const lx = x + (w - labelW) / 2;
      const ly = y - labelH / 2;
      ctx.fillStyle = "#800000";
      this.roundRect(lx, ly, labelW, labelH, labelH / 2);
      ctx.fill();
      ctx.lineWidth = 6;
      ctx.strokeStyle = "#D4AF37";
      ctx.stroke();
      ctx.fillStyle = "#FFD700";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillText(label, x + w / 2, ly + labelH / 2 + 4);
      ctx.textBaseline = "alphabetic";
    },
    drawArrow(cx, cy) {
      const ctx = this.ctx;
      const r = 80;
      ctx.save();
      ctx.shadowColor = "rgba(0,0,0,0.3)";
      ctx.shadowBlur = 20;
      ctx.fillStyle = "#800000";
      ctx.beginPath();
      ctx.arc(cx, cy, r, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();
      ctx.lineWidth = 8;
      ctx.strokeStyle = "#D4AF37";
      ctx.beginPath();
      ctx.arc(cx, cy, r, 0, Math.PI * 2);
      ctx.stroke();

      ctx.fillStyle = "#FFD700";
      ctx.beginPath();
      ctx.moveTo(cx - 38, cy - 18);
      ctx.lineTo(cx + 5, cy - 18);
      ctx.lineTo(cx + 5, cy - 45);
      ctx.lineTo(cx + 48, cy);
      ctx.lineTo(cx + 5, cy + 45);
      ctx.lineTo(cx + 5, cy + 18);
      ctx.lineTo(cx - 38, cy + 18);
      ctx.closePath();
      ctx.fill();
    },
    // Outlined banner text centred in a box; wraps to maxLines and shrinks to fit.
    // Default style: maroon with a yellow outline.
    drawHeaderTitle(text, cx, top, bottom, maxW, opts = {}) {
      if (!text) return;
      const { maxSize = 170, maxLines = 2, fill = "#8B1A1A", stroke = "#FFE135" } = opts;
      const ctx = this.ctx;
      let size = maxSize;
      let lines;
      do {
        ctx.font = `bold ${size}px "Hind Madurai", sans-serif`;
        lines = this.wrapLines(text, maxW);
        if (lines.length <= maxLines && lines.length * size * 1.15 <= bottom - top - 20) break;
        size -= 4;
      } while (size > 30);

      const lineH = size * 1.15;
      let y = (top + bottom) / 2 - (lines.length * lineH) / 2 + size * 0.85;
      ctx.textAlign = "center";
      ctx.lineJoin = "round";
      ctx.lineWidth = size * 0.12;
      ctx.strokeStyle = stroke;
      ctx.fillStyle = fill;
      for (const line of lines) {
        ctx.strokeText(line, cx, y);
        ctx.fillText(line, cx, y);
        y += lineH;
      }
    },
    // Yellow rounded pill with maroon text, below the headline (like the original banner).
    drawTaglinePill(text, cx, top, h, maxW) {
      if (!text) return;
      const ctx = this.ctx;
      const pad = h * 0.6;
      let size = h * 0.62;
      ctx.font = `bold ${size}px "Hind Madurai", sans-serif`;
      while (ctx.measureText(text).width > maxW - pad * 2 && size > 30) {
        size -= 2;
        ctx.font = `bold ${size}px "Hind Madurai", sans-serif`;
      }
      const w = Math.min(maxW, ctx.measureText(text).width + pad * 2);

      ctx.save();
      ctx.shadowColor = "rgba(0,0,0,0.3)";
      ctx.shadowBlur = 16;
      ctx.shadowOffsetY = 6;
      ctx.fillStyle = "#FFF35C";
      this.roundRect(cx - w / 2, top, w, h, h * 0.3);
      ctx.fill();
      ctx.restore();

      ctx.fillStyle = "#8B1A1A";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillText(text, cx, top + h / 2 + size * 0.06);
      ctx.textBaseline = "alphabetic";
    },
    // One column of the info band: small maroon label, bold value, optional second line.
    drawInfo(align, x, labelY, valueY, maxW, label, value, extra) {
      const ctx = this.ctx;
      ctx.textAlign = align;
      ctx.font = 'bold 44px "Hind Madurai", sans-serif';
      ctx.fillStyle = "#800000";
      ctx.fillText(label, x, labelY);

      ctx.fillStyle = "#1a1a1a";
      this.fitText(value || "—", x, valueY, maxW, 60, "bold");
      if (extra) {
        ctx.fillStyle = "#333333";
        this.fitText(extra, x, valueY + 70, maxW, 52, "500");
      }
    },
    // Draws a single line, shrinking the font until it fits maxW.
    fitText(text, x, y, maxW, size, weight) {
      const ctx = this.ctx;
      let s = size;
      do {
        ctx.font = `${weight} ${s}px "Hind Madurai", sans-serif`;
        if (ctx.measureText(text).width <= maxW) break;
        s -= 2;
      } while (s > 28);
      ctx.fillText(text, x, y, maxW);
    },
    flagGradient(top, bottom) {
      const g = this.ctx.createLinearGradient(0, top, 0, bottom);
      g.addColorStop(0, "#800000");
      g.addColorStop(0.45, "#800000");
      g.addColorStop(0.45, "#FFD700");
      g.addColorStop(0.55, "#FFD700");
      g.addColorStop(0.55, "#800000");
      g.addColorStop(1, "#800000");
      return g;
    },
    roundRect(x, y, w, h, r) {
      const ctx = this.ctx;
      ctx.beginPath();
      ctx.moveTo(x + r, y);
      ctx.arcTo(x + w, y, x + w, y + h, r);
      ctx.arcTo(x + w, y + h, x, y + h, r);
      ctx.arcTo(x, y + h, x, y, r);
      ctx.arcTo(x, y, x + w, y, r);
      ctx.closePath();
    },
    wrapLines(text, maxWidth) {
      const lines = [];
      for (const para of text.split("\n")) {
        if (!para.trim()) continue;
        let line = "";
        for (const word of para.split(" ")) {
          const test = line ? `${line} ${word}` : word;
          if (line && this.ctx.measureText(test).width > maxWidth) {
            lines.push(line);
            line = word;
          } else {
            line = test;
          }
        }
        if (line) lines.push(line);
      }
      return lines;
    },
    loadImage(src) {
      return new Promise((resolve) => {
        const img = new Image();
        img.onload = () => resolve(img);
        img.onerror = () => resolve(null);
        img.src = src;
      });
    },
    exportAsImage() {
      return this.$refs.canvas.toDataURL("image/png");
    },
  },
};
</script>

<style scoped>
.ba-canvas-container {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
  background: #f0f0f0;
  padding: 20px;
  overflow: hidden;
}
.ba-canvas {
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  object-fit: contain;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  background: white;
}
</style>
