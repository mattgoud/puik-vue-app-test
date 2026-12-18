<template>
  <puik-tab-navigation name="test-tabs" :default-position="1">
    <puik-tab-navigation-group-titles aria-label="Test tabs">
      <puik-tab-navigation-title :position="1">General</puik-tab-navigation-title>
      <puik-tab-navigation-title :position="2">Shipping</puik-tab-navigation-title>
      <puik-tab-navigation-title :position="3" disabled>Disabled</puik-tab-navigation-title>
    </puik-tab-navigation-group-titles>
    <puik-tab-navigation-group-panels>
      <puik-tab-navigation-panel :position="1">General settings (arrow keys move between tabs).</puik-tab-navigation-panel>
      <puik-tab-navigation-panel :position="2">Shipping settings.</puik-tab-navigation-panel>
      <puik-tab-navigation-panel :position="3">Never shown.</puik-tab-navigation-panel>
    </puik-tab-navigation-group-panels>
  </puik-tab-navigation>
</template>
