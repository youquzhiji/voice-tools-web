<template>
  <div id="PitchResGraph">
    <div class="no-features" v-if="!stats.fem_prob">
      Sorry, audio is too short, no frequency feature was detected.
    </div>
    <BubbleChart class="chart" v-else :chartData="chartData" :options="options"/>
  </div>
</template>

<script lang="ts">
import {Options, Vue} from 'vue-class-component';
import {BubbleChart} from "vue-chart-3";
import {Chart, ChartData, ChartOptions, ScaleOptions} from "chart.js";
import {Prop} from "vue-property-decorator";
import {StatsResult} from "@/views/comp/ClassificationResults.vue";
import {piecewise} from "@/js/Utils";
import kdeAnchors from "@/data/vox1_kde_anchors.json";


const scaleOptions: ScaleOptions = {
  position: 'center',
  min: 0,
  max: 1,
  ticks: {
    padding: -15,
    showLabelBackdrop: true,
    count: 5,
    callback: (value: number, i, ticks) => value.toFixed(2)
  },
  grid: {
    drawBorder: false
  }
}

const sharedAnnotationOptions = {
  // backgroundColor: 'rgba(255,255,255,0.38)',
  borderRadius: 10,
  font: {
    size: 15
  }
}

const gray = 'rgba(136,136,136,0.76)'
const labelMargin = 0.03

type Anchors = [number, number, number, number]

const toAnchors = (a: typeof kdeAnchors.pitch): Anchors => [a.m_p1, a.m_mean, a.f_mean, a.f_p99]

const axisAnchors = {
  pitch: toAnchors(kdeAnchors.pitch),
  f1: toAnchors(kdeAnchors.f1),
  f2: toAnchors(kdeAnchors.f2)
}


@Options({components: {BubbleChart}})
export default class PitchResGraph extends Vue
{
  @Prop() stats: StatsResult

  /**
   * The user's position: y is pitch, x is resonance (average of the F1 and F2 positions)
   */
  get position(): {x: number, y: number}
  {
    const means = this.stats.means
    return {
      x: (piecewise(means.f1, axisAnchors.f1) + piecewise(means.f2, axisAnchors.f2)) / 2,
      y: piecewise(means.pitch, axisAnchors.pitch)
    }
  }

  /**
   * Whether the user's means can be plotted, otherwise the point is not drawn
   */
  get valid(): boolean
  {
    const {x, y} = this.position
    return !isNaN(x) && !isNaN(y)
  }

  get options(): ChartOptions
  {
    const annotations: {[index: string]: any} = {
      topRight: {...sharedAnnotationOptions,
        type: 'label',
        xValue: 0.75,
        yValue: 0.75,
        content: ['Feminine', 'Average'],
        color: 'rgba(255,65,65,0.46)',
      },
      bottomLeft: {...sharedAnnotationOptions,
        type: 'label',
        xValue: 0.25,
        yValue: 0.25,
        content: ['Masculine', 'Average'],
        color: 'rgba(75,138,255,0.76)',
      },
      center: {...sharedAnnotationOptions,
        type: 'label',
        xValue: 0.5,
        yValue: 0.5,
        content: ['Androgyny'],
        color: gray,
        backgroundColor: 'white',
      },
      lowPitch: {...sharedAnnotationOptions,
        type: 'label',
        xValue: 0.5,
        yValue: labelMargin,
        content: ['Low Pitch'],
        color: gray
      },
      highPitch: {...sharedAnnotationOptions,
        type: 'label',
        xValue: 0.5,
        yValue: 1 - labelMargin,
        content: ['High Pitch'],
        color: gray
      },
      lowResonance: {...sharedAnnotationOptions,
        type: 'label',
        xValue: labelMargin,
        yValue: 0.5,
        rotation: -90,
        content: ['Dark Resonance'],
        color: gray
      },
      highResonance: {...sharedAnnotationOptions,
        type: 'label',
        xValue: 1 - labelMargin,
        yValue: 0.5,
        rotation: 90,
        content: ['Bright Resonance'],
        color: gray
      },
    }

    if (this.valid)
    {
      annotations.you = {
        type: 'label',
        xValue: this.position.x,
        yValue: this.position.y,
        content: ["You"],
        color: 'rgba(119,119,119,0.63)',
        font: {size: 11}
      }
    }

    return {
      maintainAspectRatio: false,
      scales: {
        x: {...scaleOptions},
        y: {...scaleOptions, ticks: {...scaleOptions.ticks, padding: -19}},
      },
      animation: false,
      plugins: {
        legend: {
          display: false
        },
        annotation: {
          annotations
        }
      }
    }
  }

  get chartData(): ChartData
  {
    return {
      datasets: [
        {
          backgroundColor: '#ffffff',
          borderColor: '#777777',
          radius: 15,
          data: this.valid ? [this.position] : []
        }
      ]
    }
  }
}
</script>

<style lang="sass" scoped>
#PitchResGraph
  height: 100%
  background: linear-gradient(45deg, rgba(129, 218, 255, 0.4), white, rgba(255, 190, 200, 0.4))

  .chart
    height: 100%

.no-features
  color: #ff8383
</style>
