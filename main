// Center the map on the Strait of Hormuz and set map options
Map.setCenter(56.25, 26.65, 9);
Map.setOptions("Hybrid");
Map.setControlVisibility({ all: false });

// Import the Digital Surface Model (DSM) from the ALOS World 3D-30 dataset
var dem = ee.ImageCollection("JAXA/ALOS/AW3D30/V3_2").mean().select("DSM");

// Import the Sentinel 1 dataset (Using VV polarization as defined in the tutorial)
var s1 = ee
  .ImageCollection("COPERNICUS/S1_GRD")
  .filter(ee.Filter.listContains("transmitterReceiverPolarisation", "VV"))
  .filter(ee.Filter.eq("instrumentMode", "IW"))
  .sort("system:time_start");

// Define the default area of interest for the Strait of Hormuz
var hormuz = ee.Geometry.Polygon([
  [
    [55.20, 26.00], 
    [55.20, 27.30], 
    [57.30, 27.30], 
    [57.30, 26.00]
  ]
]);

var drawingTools = Map.drawingTools();

// Remove any existing layers
while (drawingTools.layers().length() > 0) {
  var layer = drawingTools.layers().get(0);
  drawingTools.layers().remove(layer);
}

// Add a dummy layer to the drawing tools object
var dummyGeometry = ui.Map.GeometryLayer({ geometries: null })
  .fromGeometry(hormuz)
  .setShown(false);

drawingTools.layers().add(dummyGeometry);

// Create a function that clears existing geometries and lets the user draw a rectangle
function drawPolygon() {
  var layers = drawingTools.layers();
  layers.get(0).geometries().remove(layers.get(0).geometries().get(0));
  drawingTools.setShape("rectangle");
  drawingTools.draw();
}

function getVectors(img) {
  var aoi = drawingTools.layers().get(0).getEeObject();

  // The image is ALREADY masked now, so gt(0) only evaluates water pixels
  var cutoff = img.clip(aoi).select("VV").gt(0);

  // Convert the raster image to a FeatureCollection of points
  var points = cutoff.reduceToVectors({
    geometry: aoi,
    scale: scaleSlider.getValue(),
    geometryType: "centroid",
    eightConnected: true,
    maxPixels: 1e13,
    tileScale: 16 // Keep this to prevent capacity errors
  });

  var count = points.size();
  var date = ee.Date(img.get("system:time_start"));
  
  return points.set("count", count).set("system:time_start", date);
}

function viz(aoi, vectors, s1Filtered) {
  var empty = ee.Image().byte();
  var outline = empty.paint({
    featureCollection: aoi,
    color: 1,
    width: 3,
  });

  var aoi_layer = ui.Map.Layer(outline, { palette: "red" }, "AOI");
  var vectorLayer = ui.Map.Layer(vectors.flatten(), { color: "#39ff14" }, "Vectors");
  var sarLayer = ui.Map.Layer(s1Filtered, { min: [-25, -20, -25], max: [0, 10, 0], opacity: 0.8 }, "SAR");

  Map.layers().set(0, sarLayer);
  Map.layers().set(1, vectorLayer);
  Map.layers().set(2, aoi_layer);
}

var drawButton = ui.Button({
  label: "🔺" + " Draw a Polygon",
  onClick: drawPolygon,
  style: { stretch: "horizontal" },
});

// Declare tracking variables in global scope
var currentVectors;
var daterangeVectors;

var scaleSlider = ui.Slider({
  min: 1,
  max: 100,
  value: 80,
  step: 1,
  onChange: function() { daterangeVectors(); },
  style: { width: "70%" },
});

var scaleLabel = ui.Label("Ship Size: ");
var scalePanel = ui.Panel({
  widgets: [scaleLabel, scaleSlider],
  style: { stretch: "horizontal" },
  layout: ui.Panel.Layout.Flow("horizontal"),
});

// Set strictly to your timeline
var dateSlider = ui.DateSlider({
  value: "2025-06-10", 
  start: "2014-01-01",
  end: "2027-01-01", 
  period: 365,
  onChange: function() { daterangeVectors(); },
  style: { width: "95%" },
});

function filterDay (callback) {
  var date = ee.Date(callback);
  var vectorDay = currentVectors.filterDate(date, date.advance(1, 'day'));
  
  // Apply DEM mask dynamically to the daily visualization
  var s1Day = s1.filterDate(date, date.advance(1, 'day'))
                .map(function(img) { return img.updateMask(dem.lte(0)); })
                .max();

  var aoi = drawingTools.layers().get(0).getEeObject();
  viz(aoi, vectorDay, s1Day);
}

daterangeVectors = function () {
  var range = ee.DateRange(
    ee.Date(dateSlider.getValue()[0]),
    ee.Date(dateSlider.getValue()[1])
  );

  var aoi = drawingTools.layers().get(0).getEeObject();
  drawingTools.layers().get(0).setShown(false);

  // THE FIX: Intercept the S1 data and permanently mask out anything above sea level (0m)
  var s1Filtered = s1.filterDate(range.start(), range.end())
    .filterBounds(aoi)
    .map(function(img) {
      return img.updateMask(dem.lte(0)); 
    });
  
  // Now run the vector aggregation on the clean, water-only data
  currentVectors = s1Filtered.map(getVectors);

  // Visualize the results
  viz(aoi, currentVectors, s1Filtered.max());

  var chart = ui.Chart.feature
    .byFeature({
      features: currentVectors,
      xProperty: "system:time_start",
      yProperties: ["count"],
    })
    .setOptions({
      title: "Daily Number of Ships in Area of Interest",
      vAxis: { title: "Ship Count" },
      explorer: { axis: "horizontal" },
      lineWidth: 2,
      series: "Area of Interest",
    });

  controlPanel.widgets().set(4, chart);
  chart.onClick(filterDay);
};

var controlPanel = ui.Panel({
  widgets: [
    ui.Label("SAR Ship Detection - Strait of Hormuz", {
      fontWeight: "bold",
      fontSize: "20px",
    }),
    ui.Label(
      "This tool identifies ships using Synthetic Aperture Radar imagery. Use the date slider below to analyze a given year. Click on the graph to show ships on a given day.",
      { whiteSpace: "wrap" }
    ),
    dateSlider,
    ui.Label(), // Placeholder for the chart
    scalePanel,
    ui.Label(
      "Click the button below and draw a rectangle on the map to count ships in a custom area."
    ),
    drawButton
  ],
  style: {maxWidth: "400px"},
  layout: ui.Panel.Layout.flow("vertical", true),
});

// Add the control panel to the map
ui.root.insert(0,controlPanel);

// Trigger the daterangeVectors function when the user draws a polygon
drawingTools.onDraw(ui.util.debounce(daterangeVectors, 500));

// Run the daterangeVectors function to initialize the map
daterangeVectors();
