# Tutorial

## First, Construct

```python
import SpaGradient as spg
import anndata as ad
import numpy as np
adata_tube=ad.read_h5ad("apt.h5ad")
pc_model = spg.construct_pc(adata=adata_tube.copy(),spatial_key="align_spatial_3d")
embryo_mesh = spg.construct_surface(pc=pc_model, uniform_pc = False, smooth=5000, scale_factor=1)

```