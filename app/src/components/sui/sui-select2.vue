<template>
	<select
		class="sui-select"
		:class="{ 'sui-select-sm': isSmall }"
		:id="id"
		:aria-labelledby="labelId"
		:aria-describedby="descriptionId"
		:disabled="disabled"
	>
		<option></option>
	</select>
</template>

<script>
export default {
	name: 'SuiSelect2',

	props: [
		'id',
		'options',
		'value',
		'isSmall',
		'labelId',
		'descriptionId',
		'placeholder',
		'disabled',
		'parentElement',
	],

	mounted() {
		this.initSelect2()
	},

	watch: {
		options(options) {
			this.initSelect2(options)
		},

		value(value) {
			jQuery('#' + this.id)
				.val(value)
				.trigger('change')
		},
	},

	destroyed() {
		this.destroySelect2()
	},

	methods: {
		/**
		 * Initialize the select2 element.
		 *
		 * @param {object} options
		 */
		initSelect2(options = null) {
			let self = this

			options = options || this.options

			let settings = {
				placeholder: this.placeholder,
				dropdownCssClass: 'sui-select-dropdown',
				data: options,
			}

			// If parent element id is set.
			if (this.parentElement) {
				settings['dropdownParent'] = jQuery('#' + this.parentElement)
			}

			jQuery('#' + this.id)
				.SUIselect2(settings)
				.on('change', function () {
					self.$emit('input', this.value)
				})
				.val(this.value)
				.trigger('change')
		},

		destroySelect2() {
			jQuery('#' + this.id)
				.off()
				.SUIselect2('destroy')
		},
	},
}
</script>
