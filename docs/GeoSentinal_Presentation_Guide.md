
# GeoSentinal — Complete Project Presentation Guide

### For Viva, Demo & Presentation Use
### No Code | Pure Explanation | All Terminology Defined

---

## SECTION 1: WHAT IS GEOSENTINAL?

GeoSentinal is an artificial intelligence powered web platform designed to analyze the damage caused by natural disasters using satellite imagery. The name combines "Geo" (Earth) and "Sentinel" (a watchkeeper or guardian), meaning it is a system that watches over the Earth and monitors destruction caused by events like hurricanes, earthquakes, floods, wildfires, and volcanic eruptions.

The core idea is this: when a natural disaster strikes, the most critical question for relief organizations, governments, and emergency responders is "how bad is it, and where exactly is the damage?" Traditional methods of assessing this involve sending people into dangerous zones, which is slow and risky. Satellite imagery allows us to look at the affected area from space — but there are thousands of images to process, and human analysts cannot work fast enough. GeoSentinal solves this by using a deep learning model to automatically scan before-and-after satellite photographs and produce a detailed damage map within seconds.

The system uses a real-world dataset called xBD, published by the Defense Innovation Unit and DIUx. This dataset contains over 22,000 satellite image pairs taken before and after 19 major disasters that occurred between 2016 and 2019, including Hurricane Harvey in Texas, the Palu Tsunami in Indonesia, the Mexico City earthquake, and multiple California wildfires. Every building in every image has been manually labeled by human experts into one of four damage categories. GeoSentinal trains its AI model on this labeled data so it can learn to recognize damage patterns by itself.

---

## SECTION 2: THE OVERALL ARCHITECTURE — HOW IS THE SYSTEM BUILT?

GeoSentinal is built as two separate systems that work together: a frontend (what the user sees) and a backend (the engine that does the heavy computation).

The frontend is built using React, which is a JavaScript library created by Facebook for building user interfaces. React allows the application to update what the user sees on screen instantly — without reloading the page — whenever the underlying data changes. This is called a Single Page Application. The user scrolls through different sections of the page rather than navigating to different URLs.

The backend is built using Flask, which is a lightweight Python web server. Python was chosen because all the major deep learning and scientific computing tools are written in Python. Flask receives requests from the frontend, runs the AI model, and sends back results.

These two systems communicate over HTTP, the same protocol used by websites. The frontend sends a request to the backend saying "please analyze this disaster," and the backend responds with the AI model's output.

The visual styling uses Tailwind CSS, a utility-based design system, and employs a modern aesthetic called glassmorphism — where elements appear like frosted glass with blurred, semi-transparent backgrounds. All animations and transitions are handled by Framer Motion, a library that makes elements slide, fade, and scale smoothly.

---

## SECTION 3: THE FRONTEND — WHAT THE USER EXPERIENCES

When a user opens GeoSentinal, the first thing they see is a loading screen. This screen plays for approximately three seconds and shows an animated satellite with orbiting rings. Behind the scenes, the application is loading all its data files and preparing the interface. The loading screen serves an important psychological purpose — it signals to the user that this is a sophisticated, data-heavy application.

Once loading completes, the user enters the main application, which is organized into eight sections that the user scrolls through vertically. This scroll-based navigation is a deliberate design choice — it tells a story. Each section builds on the previous one, guiding the user from general awareness of disasters down to specific AI analysis of a single image.

The eight sections are: the Hero section (the landing page), the Disaster Selection section (choosing what type of disaster to explore), the Browse section (browsing specific events), the Comparison section (viewing before and after satellite images), the AI Analysis section (seeing the model's damage assessment), the Interactive Map section (a global map of all disaster locations), the Statistics section (a dashboard of aggregate data), and the About section.

The navigation bar at the top of the screen remains fixed as the user scrolls. It detects which section is currently visible by checking the scroll position against each section's position on the page, and highlights the corresponding link in the navigation bar. This gives the user a constant sense of where they are in the application.

---

## SECTION 4: THE DISASTER SELECTION AND BROWSE FLOW

When the user clicks on a disaster type — say, "Hurricane" — two things happen simultaneously. First, the application stores the selected type in a global memory system called the Application Context. Second, the page smoothly scrolls down to the Browse section, where all disaster locations are automatically filtered to show only hurricanes.

The Browse section displays individual image tiles from the xBD dataset. Each tile represents one specific satellite image — and there are over three thousand such tiles across all disasters. Each tile shows the disaster name, the image identifier, the geographic location, the date the image was taken, and the number of buildings visible in that image.

The user can search by name, filter by type, severity, or country, and sort by date or building count. Pagination divides the results into pages of twelve cards each, because displaying three thousand cards simultaneously would overwhelm the browser and make it unresponsive.

When the user clicks a specific disaster card, the application scrolls to the Comparison section and displays that exact image pair — the before and after satellite photographs taken at that precise location.

---

## SECTION 5: THE COMPARISON SECTION — BEFORE AND AFTER IMAGERY

The Comparison section is where the satellite images are displayed. It uses a draggable slider that allows the user to reveal more of either the before or after image by moving a vertical divider left and right. This component is called a compare slider, and it makes the contrast between pre-disaster and post-disaster conditions immediately visually obvious.

The before images show the area as it looked prior to the disaster — intact buildings, roads, and vegetation. The after images show the same location following the event — collapsed structures, flooded streets, burned land. Because both images are taken from the same satellite at the same altitude and angle, the comparison is precise.

The images themselves are served by the Flask backend. When the frontend requests a before or after image for a specific disaster and image identifier, the backend locates the corresponding file on disk from the xBD dataset and transmits it to the browser. The backend also supports generating thumbnail versions of images for faster loading in preview contexts.

The section also shows metadata about the disaster — the location, date, number of casualties, number of displaced people, economic losses, and a description of what happened. This information is sourced from real-world records in the dataset's metadata files.

From this section, the user can trigger the AI analysis by clicking the "Run AI Analysis" button.

---

## SECTION 6: THE ARTIFICIAL INTELLIGENCE — THE SIAMUNET MODEL

This is the technical heart of the entire system. Understanding this section requires understanding several concepts in deep learning.

The AI model used in GeoSentinal is called a Siamese U-Net, also referred to as SiamUnet. To understand why this model was chosen, it is necessary to first understand what a neural network is and how it learns.

A neural network is a computational system loosely inspired by the structure of the human brain. It consists of layers of mathematical units called neurons. Each neuron receives numbers as input, multiplies them by values called weights, and produces an output number. The network processes information by passing it through many such layers in sequence. The weights are the learned knowledge — they are adjusted during training so that the network's outputs match the desired correct answers.

The type of neural network used here is called a Convolutional Neural Network, or CNN. It is specifically designed for processing images. Instead of looking at every pixel independently, a convolutional layer scans the image with a small window called a filter or kernel — typically three pixels by three pixels — and detects local patterns like edges, textures, and shapes. This scanning operation is called convolution, which is a mathematical operation that slides the filter across the image and computes a weighted sum at each position.

After each convolutional layer, a process called pooling reduces the spatial size of the data. The most common type is max pooling, which looks at each small region of the feature map and keeps only the maximum value. This accomplishes two things: it reduces the amount of data being processed, making computation faster, and it makes the detected features less sensitive to small shifts in position. For example, if a building edge appears slightly to the left or right due to camera angle variation, max pooling ensures the feature is still detected.

Another operation applied after convolution is called Batch Normalization. When thousands of numbers flow through many layers, their values can grow extremely large or extremely small, causing the network to train poorly. Batch normalization rescales these values after each layer to keep them in a stable, normalized range. This dramatically speeds up training and makes the model more reliable.

After batch normalization, an activation function is applied. The most commonly used one is called ReLU, which stands for Rectified Linear Unit. It is extremely simple — if the input is positive, it passes through unchanged; if the input is negative, it becomes zero. This introduces non-linearity into the network, which is essential because without it, stacking multiple layers would be mathematically equivalent to having just one layer.

Now, understanding the U-Net architecture: A U-Net is a specific CNN architecture originally developed for medical image segmentation. Unlike a standard network that produces a single output for the whole image, a U-Net produces an output for every single pixel in the image — classifying each pixel into a category. This is called semantic segmentation. The architecture is named "U-Net" because it looks like the letter U when drawn as a diagram.

The left side of the U is the encoder, which progressively compresses the image through convolutional layers and pooling operations, extracting higher-level features at each stage. The right side is the decoder, which progressively expands the compressed representation back to the original image size using operations called upsampling or transposed convolution. Transposed convolution is essentially the reverse of convolution — it takes a small, compressed feature map and expands it to a larger spatial size. At each level of the decoder, the features from the corresponding encoder level are concatenated (joined together) with the upsampled features. These connections are called skip connections, and they are what makes U-Net powerful — they allow the decoder to use both high-level context from the bottleneck and fine-grained spatial detail from the encoder.

The Siamese aspect comes from the fact that GeoSentinal needs to compare two images — before and after the disaster. A standard U-Net can only process one image at a time. A Siamese network runs two identical encoder streams in parallel, one for the pre-disaster image and one for the post-disaster image. The encoders share the exact same weights — they are literally the same network applied to two different inputs. After encoding both images independently, the network computes the difference between their feature maps at each level. This difference represents what has changed between the two images. The decoder then processes this difference to produce the final damage classification.

The bottleneck is the deepest, most compressed level of the network — where the most abstract and high-level features are computed. The Siamese damage detection head starts from the bottleneck difference between the post and pre disaster images, and progressively reconstructs the spatial resolution while incorporating difference features from each encoder level.

The final output of the network is a damage mask — a two-dimensional grid the same size as the input image, where each cell contains a number from 0 to 4. These five numbers correspond to five damage classes: zero is background (no building present), one is no damage, two is minor damage, three is major damage, and four is destroyed. This is what is meant by five-class semantic segmentation — the network classifies every pixel into one of five categories.

The process of converting the raw network output into class labels is called argmax. The network actually produces five values per pixel — one score per class — representing how confident it is about each class. The argmax operation picks the class with the highest confidence score and assigns that class to the pixel.

---

## SECTION 7: HOW THE MODEL WAS TRAINED

Training a neural network means finding the right values for all the weights — potentially millions of numbers — so that the network produces correct outputs for any input.

Training is done by showing the network pairs of before and after images, then comparing its prediction to the true damage labels provided by human annotators in the xBD dataset. The difference between the prediction and the truth is measured by a mathematical function called the loss function. The goal of training is to minimize this loss.

The weights are adjusted using a process called backpropagation. After computing the loss, the algorithm calculates how much each weight contributed to the error using a mathematical technique called gradient descent. It then nudges each weight slightly in the direction that reduces the loss. This process repeats for thousands of iterations across the entire dataset, and with each iteration the model becomes slightly more accurate.

The number of times the entire dataset is passed through the network during training is called the number of epochs. A batch is a subset of the training data processed together before the weights are updated — this is more computationally efficient than updating after every single image.

The xBD dataset is divided into a training set and a test set. The model only learns from the training set. The test set is held back and used to measure how well the model performs on data it has never seen before — this is what measures true generalization ability.

---

## SECTION 8: HOW INFERENCE WORKS — FROM BUTTON CLICK TO RESULT

When the user clicks "Run AI Analysis," the following sequence of events occurs:

The frontend sends an HTTP POST request to the Flask backend. This request contains the disaster name and image identifier telling the backend which image pair to analyze.

The backend receives this request and first locates the corresponding satellite image files on disk using a component called the XBD Data Processor. This component knows the folder structure of the xBD dataset and can find the pre-disaster and post-disaster PNG files by constructing the correct file paths.

The images are then loaded into memory and preprocessed. Preprocessing involves resizing both images to a standard size of 256 by 256 pixels and converting them from their raw pixel values (which range from 0 to 255) to normalized floating point numbers between 0 and 1. This normalization is important because neural networks train and perform better when their inputs are in a consistent numerical range.

The preprocessed images are then passed through the SiamUnet model. The model processes both images simultaneously through its Siamese encoder, computes the difference at the bottleneck level, and produces the five-channel pixel-level output. The argmax operation converts this to the final damage mask.

From the damage mask, the backend generates two visual outputs. The first is a heatmap — a colored version of the damage mask where each damage class is assigned a distinct color. Green pixels represent undamaged areas, yellow represents minor damage, orange represents major damage, and red represents destroyed structures. The second is an overlay — the heatmap blended transparently onto the original post-disaster satellite image, allowing the user to see exactly where on the actual ground the damage occurred.

The backend also calculates damage statistics by counting how many pixels fall into each damage class and computing the percentage of the total image area they represent. It computes a severity score — a weighted average where destroyed pixels count the most and minor damage counts the least — producing a single number from 0 to 100 that summarizes the overall severity.

The heatmap and overlay images are converted from their raw pixel arrays into Base64 strings. Base64 is an encoding format that converts binary image data into a string of text characters, which can be safely transmitted as part of a JSON response (JSON is the standard text format for web API communication).

The frontend receives this response, decodes the Base64 strings back into displayable images, and renders the results in the AI Analysis section. The damage distribution bars animate from zero to their final percentages, and the four key performance indicator cards display the affected area, severity level, infrastructure damage percentage, and population impact estimate.

---

## SECTION 9: IF THE BACKEND IS OFFLINE — THE DEMO MODE

GeoSentinal includes an intelligent fallback mechanism for situations where the backend is unavailable — such as during a presentation without an active server, or when the AI model weights file has not been downloaded.

If the frontend cannot reach the backend, it does not crash or show an error to the user. Instead, it generates realistic mock results using a mathematical algorithm. The mock results use randomized damage percentages that follow realistic distributions — they are not purely random but are weighted so that major disasters show higher damage levels. These percentages always sum to 100 percent, and the severity score is computed using the same formula as the real model.

On the backend side, if the model weights file is not present, the system falls back to a method called image differencing. This technique subtracts the pixel values of the pre-disaster image from the post-disaster image. Where pixels have changed significantly between the two images, the difference value is large; where they are similar, the difference is small. Thresholds are applied to classify small differences as no damage, medium differences as minor damage, large differences as major damage, and very large differences as destroyed. While less accurate than the trained neural network, this approach still produces visually meaningful results because physical destruction does cause detectable pixel changes.

---

## SECTION 10: THE INTERACTIVE MAP

The Interactive Map section uses a library called Leaflet to render an interactive world map. Leaflet is an open-source JavaScript library specifically designed for mobile-friendly interactive maps. The map tiles — the actual visual map imagery — are fetched from OpenStreetMap, a community-maintained open-source map of the world.

On top of this base map, the application plots markers for all disaster locations in the dataset. Each marker is styled as a teardrop shape whose fill color indicates the disaster type and whose border color indicates the severity level. When a user clicks a marker, a popup appears showing detailed information about that disaster, including a mini pie chart showing the damage breakdown for that location.

The application supports marker clustering — when zoomed out, nearby markers are grouped into a single cluster marker showing the count of locations in that area. As the user zooms in, clusters break apart into individual markers. This is essential because displaying three thousand individual markers simultaneously at the world map level would make the map unreadable.

The map also supports filtering by disaster type, severity, country, date range, and minimum destruction rate. There is a location search feature powered by the Nominatim API — a geocoding service provided by OpenStreetMap — that allows the user to type any city or location name and have the map fly to that location with a smooth animated zoom.

The map also displays a damage heatmap layer — an overlay where locations are colored based on casualty counts, creating a visual density map of disaster impact across the globe.

---

## SECTION 11: THE STATISTICS DASHBOARD

The Statistics section is a data analytics dashboard showing aggregate metrics computed across the entire xBD dataset. The data displayed here is pre-computed — meaning the calculations were done once by a Python script and saved as a JSON file, which the application reads at startup. This approach avoids the need for expensive real-time computation on every page load.

The dashboard shows eight key performance indicators: total disasters analyzed, countries covered, AI accuracy rate, images processed, buildings analyzed, total casualties, people displaced, and total economic losses.

Four types of charts are used, all built with Chart.js, which is a JavaScript data visualization library. A line chart shows the monthly distribution of disasters across the years, revealing seasonal patterns — for example, hurricane season peaks between August and November. A pie chart shows the proportion of each disaster type in the dataset. A doughnut chart shows the distribution of severity levels. Animated bar graphs show the top affected regions and their relative impact.

---

## SECTION 12: THE DATA PIPELINE — HOW THE JSON DATA FILES WERE CREATED

The JSON data files used by the frontend were not manually written. They were generated by a series of Python scripts that process the raw xBD dataset.

The first script scans all the image files in the dataset and extracts metadata — the disaster name, image identifier, geographic coordinates embedded in the image files (known as GeoJSON metadata in the xBD format), and building count from the annotation files. This produces a coordinates data file containing over three thousand location records.

A second script aggregates this location data along with real-world disaster information (casualties, economic losses, descriptions) from carefully researched metadata dictionaries to produce the disasters JSON file and the locations JSON file.

A third script computes all the statistics needed for the dashboard — counting disasters by type, averaging damage levels, ranking regions by impact — and saves the results as the dashboard analytics JSON file.

This data pipeline approach means the frontend is fast and works without a database. All the analytical data is pre-computed and stored as static files, which the browser can load in milliseconds.

---

## SECTION 13: THE EVALUATION SCRIPT — MEASURING MODEL ACCURACY

The evaluation script measures how accurately the SiamUnet model classifies damage categories on the test set of the xBD dataset.

The primary metric used is Intersection over Union, commonly abbreviated as IoU. For each damage class, IoU measures the overlap between what the model predicted and what the ground truth labels say. Specifically, it computes the area of intersection (pixels correctly classified) divided by the area of union (all pixels that were either predicted or actually belonging to that class). A perfect score is 1.0 and the worst is 0. The Mean IoU is the average across all five classes.

The second metric is the F1 Score. This is the harmonic mean of precision and recall. Precision measures, of all pixels the model labeled as destroyed, what fraction were actually destroyed. Recall measures, of all pixels that were actually destroyed, what fraction did the model correctly identify. The F1 Score balances both, rewarding models that are both precise and thorough.

The evaluation also produces a confusion matrix — a five-by-five grid where each row represents the true class and each column represents the predicted class. The diagonal of this matrix shows correct predictions. Off-diagonal entries reveal which classes are being confused with which — for example, the model might occasionally confuse major damage with destroyed, but rarely confuse no damage with destroyed.

---

## SECTION 14: KEY TERMINOLOGY QUICK REFERENCE

Convolution: A mathematical scanning operation where a small filter slides across an image and computes weighted sums to detect patterns like edges and textures.

Pooling: A downsampling operation that reduces the spatial size of data by keeping only summary values (usually the maximum) from each region, making the network faster and more robust.

Batch Normalization: Rescaling the outputs of a layer to keep values in a stable range, which speeds up training and improves model stability.

ReLU: An activation function that passes positive values unchanged and sets negative values to zero, introducing non-linearity into the network.

Encoder: The compressing half of a U-Net that extracts features while reducing spatial dimensions.

Decoder: The expanding half of a U-Net that reconstructs spatial resolution from compressed features to produce pixel-level predictions.

Skip Connections: Direct connections from encoder layers to corresponding decoder layers that preserve fine spatial detail.

Bottleneck: The deepest, most compressed layer of the network containing the highest-level abstract features.

Siamese Network: A network architecture with two identical branches that process two inputs independently using shared weights, enabling comparison between inputs.

Semantic Segmentation: Classifying every single pixel in an image into a category, producing a full-resolution output mask.

Argmax: The operation of selecting the class with the highest confidence score for each pixel.

Damage Mask: The pixel-level output of the model where each pixel value represents a damage category (0 through 4).

Heatmap: A colored visualization of the damage mask where colors represent damage severity.

Overlay: The heatmap blended transparently onto the original image for spatial context.

Base64: An encoding that converts binary data (like images) into text characters for safe transmission in JSON.

xBD Dataset: The eXtreme Building Damage dataset — 22,000 satellite image pairs of 19 real disasters with expert-labeled building damage annotations.

GeoJSON: A standard format for encoding geographic data including coordinates, used by the xBD dataset to store image location information.

Geocoding: Converting a place name (like "Houston") into geographic coordinates (latitude and longitude).

Leaflet: An open-source JavaScript library for building interactive maps.

REST API: A standard way for software systems to communicate over HTTP using requests and responses in JSON format.

Flask: A lightweight Python web framework used to build the backend server.

React: A JavaScript library for building user interfaces that update efficiently without page reloads.

Context: In React, a global memory system that allows any component in the application to access shared data without passing it through every intermediate component.

Hook: A function in React that allows components to use state and other features. Custom hooks encapsulate reusable data-fetching logic.

Glassmorphism: A modern UI design style where elements appear as frosted glass with blurred, semi-transparent backgrounds.

---

## SECTION 15: THE COMPLETE USER JOURNEY — A NARRATIVE WALKTHROUGH

Imagine you are a disaster relief coordinator. You have just received news that a hurricane has struck the Gulf Coast of the United States. You open GeoSentinal.

The application loads with a dramatic animation showing a satellite orbiting the Earth. Within three seconds, the interface is ready.

You are on the Hero section — a dark, premium-looking landing page with animated floating particles and glowing gradient orbs. Large text announces "GeoSentinal: AI-Powered Satellite Disaster Analysis." You click "Explore Analysis."

The page smoothly scrolls down to the Disaster Selection section, where six disaster type tiles are displayed. You click the Hurricane tile. The application remembers your choice and scrolls further down to the Browse section.

The Browse section now shows hundreds of satellite image tiles, all filtered to show only hurricane events. You see Hurricane Harvey, Hurricane Florence, Hurricane Michael, and others. You click on a Harvey location near Houston, Texas.

The page scrolls to the Comparison section. On the left side of a drag slider, you see a satellite photograph of a residential neighborhood in Houston — intact houses, green lawns, clear roads. You drag the slider to the right, revealing the after image: streets submerged in floodwater, rooftops barely visible above the surface, vehicles displaced by the storm surge.

In the side panel, you see the disaster metadata: 107 casualties, 30,000 displaced, $125 billion in economic damage. You are looking at the real aftermath of one of the costliest natural disasters in American history.

You click "Run AI Analysis." A loading spinner appears with the text "Processing satellite imagery with SiamUnet model." The Flask backend receives the request, loads the satellite images from disk, runs them through the Siamese U-Net — both the pre-disaster and post-disaster images are encoded in parallel, their feature differences are computed at every layer from the most abstract bottleneck features down to the finest pixel-level details, and the decoder reconstructs a pixel-level damage map.

Within moments, the page scrolls to the AI Analysis section. Four cards appear: Affected Area in square kilometers, Severity Level (Critical), Infrastructure Damage percentage, and Estimated Population Impact. Below these cards, two images appear side by side — the damage heatmap showing a mosaic of green (intact), yellow (minor), orange (major), and red (destroyed) pixels over the Houston neighborhood, and the damage overlay showing the same colors blended transparently onto the actual satellite photograph so you can see precisely which streets and which buildings suffered which level of damage.

Animated bars fill from left to right showing: 12% destroyed, 28% major damage, 31% minor damage, 29% intact. The overall severity score reads 68 out of 100. A summary box states the disaster has been classified as High severity.

You scroll down to the Global Map. You can see markers for all 19 disasters in the dataset plotted on a world map. The Houston area has an orange marker — high severity. You click it and a popup appears with the full damage breakdown and a small pie chart. You then search for "New Orleans" and the map smoothly flies to Louisiana.

Finally you scroll to the Statistics Dashboard. You see that across all disasters in the dataset, 847 images have been processed covering 15 countries. Line charts show that the most disaster-active months are August through October. The Americas account for 67% of disasters in the dataset. The deadliest single event was the Palu Tsunami in Indonesia with over 4,000 casualties.

You close your laptop. In minutes, you have gained a comprehensive understanding of hurricane damage patterns that would have taken days of manual analysis.

This is what GeoSentinal does. This is why every piece of it — the AI model, the data pipeline, the interactive visualizations, the offline fallback, the real-time inference — exists.

---

*End of GeoSentinal Presentation Guide*
*Prepared for academic presentation and project viva*
