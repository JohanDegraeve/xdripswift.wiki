# Memory Management Glucose Chart

GlucoseChartManager.swift

The chart stores glucose points in [glucoseChartPoints](https://github.com/JohanDegraeve/xdripswift/blob/06080196dff5ef4a757f5fd72759c2407635d302/xdrip/Managers/Charts/GlucoseChartManager.swift#L14)

## memory management while user is panning

While user is panning backward, the glucoseChartPoints array will get bigger and bigger, which will slow down the panning.
To avoid that, a clean up of the array if a maximum number of elements is stored. This maximum is defined in [the constant maximumElementsInGlucoseChartPointsArray:Int](https://github.com/JohanDegraeve/xdripswift/blob/master/xdrip/Constants/ConstantsGlucoseChart.swift#L99)
When this amount is reached, the array is renewed (ie emptied) and rebuilt with new glucoseChartPoints, depending on where in time the user is currently looking at

This variable is set by testing on an old iPhone SE, seeing when the panning is getting slowed down.

## cleanup when receiving memory warning

If the app receives a [memory warning](https://github.com/JohanDegraeve/xdripswift/blob/master/xdrip/View%20Controllers/Root%20View%20Controller/RootViewController.swift#L238), then also a clean up is done
[In case of memory warning, longer list of variables is set to nil](https://github.com/JohanDegraeve/xdripswift/blob/2a3927ee271ec73be2f25d8c1793e2498a98da46/xdrip/Managers/Charts/GlucoseChartManager.swift#L607) 

## clean up when going to the background

When the app [goes to the background](https://github.com/JohanDegraeve/xdripswift/blob/2a3927ee271ec73be2f25d8c1793e2498a98da46/xdrip/View%20Controllers/Root%20View%20Controller/RootViewController.swift#L373), then also all data in the chartManager is set to nil

