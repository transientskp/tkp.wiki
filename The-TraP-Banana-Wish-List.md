# The TraP/Banana Wish List

An overview of the major new science feature requiring development. This does **not** include: bug fixes, minor improvements or any software/technical improvements - refer to the respective issue trackers for these. Some are already partially covered by issues on the respective issue trackers (issues grouped depending on whether they are _TraP_ or _Banana_). They have been very roughly divided into categories depending on where they are located in the processing method. Within each category, the features have been roughly ranked by priority. Additionally they have been flagged as **high priority** if the improvements will provide an immediate big science gain as it automates stages already used in offline processing or is needed soon. Once the ideas have been designed in more depth and are ready for implementing, convert the idea into an issue on the issue trackers and add the link below. Note, some of these will require multiple issues filing.

## Inputs
1. Real time image input option (essential for AARTFAAC). **high priority**
   * TraP issues:  [391](https://github.com/transientskp/tkp/issues/483)
   * Banana issues:
2. Enable input deep image to be specified. The source finder will run on this image first and then use as a user catalogue. Do not include in variability calculations but include in new source identification. **high priority**
   * TraP issues: [391](https://github.com/transientskp/tkp/issues/391)
   * Banana issues:
3. Enable user catalogues to be uploaded and include in runcat source association. Do not include in variability calculations but include in new source identification.
   * TraP issues:
   * Banana issues:
4. Enable existing catalogues to be included in runcat source association (e.g. NVSS, VLSS, WENSS, SUMSS). Potentially option to pull straight from the Virtual Observatory (Simbad/Vizier/...). Do not include in variability calculations but include in new source identification.
   * TraP issues: [405](https://github.com/transientskp/tkp/issues/405)
   * Banana issues:
5. Subdivide images into smaller sky regions - image quality control and new source identification then using the sky regions and not the whole image. Enables mosaics to be used more effectively and for more sensitive transient searches. This also helps for the AARTFAAC images.
   * TraP issues: [451](https://github.com/transientskp/tkp/issues/451), [402](https://github.com/transientskp/tkp/issues/402)
   * Banana issues:
6. Enable difference images to be input to TraP - such as those produced by AARTFAAC TV. Transient and extreme variability only - standard variability and lightcurve tracking are not required. PySE will need to be able to detect negative and positive sources. Further thinking/testing needed for scientific requirements.
   * TraP issues:
   * Banana issues:
7. Enable polarised image data to be utilised.  Further thinking/testing needed for scientific requirements.
   * TraP issues: [400](https://github.com/transientskp/tkp/issues/400)
   * Banana issues:

## Image Quality Control
1. Implement the RMS and beam quality control checks for all images - not just LOFAR. **high priority**
   * TraP issues: [412](https://github.com/transientskp/tkp/issues/412), [512](https://github.com/transientskp/tkp/issues/512)
   * Banana issues: 
2. Include the option to use a sigma clipping to remove bad images - rather than specifying specific RMS clips. This needs to be conducted after all the images have had RMS values checked - not suitable for real-time mode so need to keep existing method. The histogram, fitted Gaussian and thresholds are to be shown on a Banana QC page. Antonia has code used for this offline. **high priority**
   * TraP issues: [512](https://github.com/transientskp/tkp/issues/512)
   * Banana issues: [71](https://github.com/transientskp/banana/issues/71)
3. Store the sum of sky area covered in sensitivity bins (not essential on an image by image basis). Use to create a sensitivity plot for the front page of Banana. See the code/method/plots that Antonia and Yvette made.
   * TraP issues: 
   * Banana issues: 
4. Option to conduct sigma clipped RMS quality control check independently on different sky regions (see e.g. Dario's PanSTARRS fields where different thresholds were needed).
   * TraP issues: [512](https://github.com/transientskp/tkp/issues/512)
   * Banana issues: 
5. Calculate the pixel mean during the RMS calculation - following the sigma clipping step. Add image quality control warning (but do not reject) if the mean of the noise is $>$0 as this can show that extended emission is not being accounted for correctly.
   * TraP issues: 
   * Banana issues: 
6. AARTFAAC specific quality control tests. Confirm if required as other checks may make these redundant.
   * TraP issues: [420](https://github.com/transientskp/tkp/issues/420)
   * Banana issues: 
7. LOFAR image QC tests: percentage of flagged data, number of baselines flagged, number of specific stations flagged, confusion noise, FoV imaged.  Confirm if required as other checks may make these redundant.
   * TraP issues: [386](https://github.com/transientskp/tkp/issues/386), [384](https://github.com/transientskp/tkp/issues/384), [383](https://github.com/transientskp/tkp/issues/383), [380](https://github.com/transientskp/tkp/issues/380), [378](https://github.com/transientskp/tkp/issues/378)
   * Banana issues: 
8. Enable a real-time adaptive RMS check, which uses recent images to determine the optimal thresholds.
   * TraP issues: 
   * Banana issues: 

## Source Quality Control
1. Distance from source extraction edge. We see a lot more false positives near image edges. **high priority**
   * TraP issues: [381](https://github.com/transientskp/tkp/issues/381)
   * Banana issues: 
2. Extracted source tests using \% errors and goodness of fit.
   * TraP issues: [385](https://github.com/transientskp/tkp/issues/385)
   * Banana issues: [81](https://github.com/transientskp/banana/issues/81)
3. Enable rejection of sources whose shape is significantly deviant from the restoring beam (for force fit = false option).
   * TraP issues: 
   * Banana issues: 
4. Enable inclusion of systematic errors in fluxes. Needs very careful thinking to ensure it does not affect variability statistics.
   * TraP issues: [399](https://github.com/transientskp/tkp/issues/399)
   * Banana issues: 
5. Enable the source finder to use a larger analysis radius than the extraction radius to mitigate against false positives due to poor modelling of the RMS noise.
   * TraP issues: 
   * Banana issues: 

## Variability and Lightcurves
1. Enable multi-resolution lightcurves. Likely to be very useful but needs further thinking about scientific requirements of this option.
   * TraP issues: [462](https://github.com/transientskp/tkp/issues/462)
   * Banana issues: 
2. Investigate inclusion of new variability parameters and machine learning strategies.
   * TraP issues: 
   * Banana issues: 

## Outputs
1. Enable real time transient and extreme variability alerts. TraP needs to produce a VOEvent format message which is initially e-mailed to users. AARTFAAC needs this soon for triggering LOFAR. **high priority**
   * TraP issues: 
   * Banana issues: 
2. Show variability plots in Banana with user input sigma thresholds - an automated with user options version of plots produced by Antonia. Enable linking directly to runcat pages when clicking on sources. **high priority**
   * TraP issues: 
   * Banana issues: [46](https://github.com/transientskp/banana/issues/46)
3. Implement a VOEvent broker to distribute the VOEvents to the wider community.
   * TraP issues: 
   * Banana issues: 
4. Plot runcat source spectrum using averaged fluxes.
   * TraP issues: 
   * Banana issues: [74](https://github.com/transientskp/banana/issues/74)
5. Automatically produce a postage-stamp movie around a transient source
   * TraP issues: 
   * Banana issues: 