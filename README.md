# Shade-App
Predicts the shade provided by buildings at any given time.

Utilized building footprint data from the City of Los Angeles. https://geohub.lacity.org/datasets/813fcefde1f64b209103107b26a8909f_0/about

This is done through gathering longitude latitude coordinates for buildings in a certain area and calculating the transformed coordinates based on the angle of the sun.
Used trigonometry given the height of the building to calculate what distance in what direction the shadow will be cast.

Assumed that the height of the building is uniform across all the vertices of the building polygon.

