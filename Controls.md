Controls in A-Frame Extras by Don McCurdy allows us to modify the controls through `custom-controls`

```html
<script>
AFRAME.registerComponent('custom-controls', {
  isVelocityActive: function () {
    return Math.random() < 0.25;
  },
  getPositionDelta: function () {
    return new THREE.Vector3(1, 0, 0);
  }
});
</script>
```