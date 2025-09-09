<script setup lang="ts">
import { defineProps } from 'vue';
const props = defineProps({
	steps: Number,
	currentStep: { type: Number, required: true }
})
</script>
<template>
	<div class="flex flex-row justify-between align-center">
		<TransitionGroup name="fadestep">
			<div v-for="(number, index) of props.steps" 
				class="flex justify-center items-center size-20" 
				:class="{ selected: index === (props.currentStep - 1) }" :key="index"
			>
				{{ currentStep > number ? '&#10003;' : index + 1 }}
			</div>
		</TransitionGroup>
	</div>
</template>
<style scoped>
.selected {
	border-bottom: 1px solid black;
}

.fadestep-enter-active, .fadestep-leave-active{
	transition: all .9s ease;
}
.fadestep-enter-from,
.fadestep-leave-to{
	opacity: 0;
}

</style>
