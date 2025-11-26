# Basic Beam Bridge

This section is mostly covered in [Quick Start](https://github.com/ATATC/CIV102-Bridge-Project/wiki/Quick-Start).

```python
from bridger import *

cross_section = CIV102Beam()
bridge = BeamBridge(452, cross_section)
```

# Beam Bridge with Varying Cross-sections

The codebase inherently supports varying cross-sections. You can pass the cross-section as a function of position into `VaryingBeamBridge`. The following bridge has a side view as a trapezoid.

```python
from bridger import *

material = Material()
params = {'top': 100.2, 'bottom': 60.7, 'thickness': 1.27, 'outreach': 28}
max_height = 180
min_height = 120
margin = 60


def cross_section(x: float) -> CrossSection:
    if x <= margin or x >= 1250 - margin:
        return CIV102Beam(**params, height=min_height)
    return CIV102Beam(**params, height=max_height - ((max_height - min_height) / (625 + 1.5 * margin)) * abs(
        x - 625 - 1.5 * margin))


bridge = VaryingBeamBridge(452, cross_section)
evaluator = Evaluator(bridge, material)
print(evaluator.maximum_load())  # (402.24314942828937, 'shear buckling')
```

# Custom Reaction Forces

This year, the supporting positions are simply the ends. It is highly likely that you have more complicated reaction force positions. To adapt to those, you need to create a new class inheriting from `BeamBridge` and override only two methods: `reaction_forces()` and `shear_forces()`.