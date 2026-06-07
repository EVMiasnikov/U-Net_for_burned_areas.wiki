<html>

<body>
    <!--StartFragment-->
    <html>

    <head></head>

    <body>
        <h2>Overview</h2>
        <p>This project provides a complete workflow for <strong>burned area detection on PlanetScope imagery using a
                U-Net semantic segmentation model</strong>. The framework is designed to work with study sites located
            in different parts of the world and supports training, fine-tuning, and prediction within a Google Colab
            environment.</p>
        <p>The primary input data are <strong>PlanetScope images</strong> and manually prepared polygon labels. Optional
            Sentinel-2 and Landsat imagery can also be incorporated as additional predictors.</p>
        <p>The entire pipeline is implemented using <strong>Jupyter notebooks in Google Colab</strong>, with data and
            outputs stored on Google Drive.</p>
        <hr>
        <h2>Features</h2>
        <ul>
            <li>
                <p>Burned area segmentation using a U-Net architecture.</p>
            </li>
            <li>
                <p>Support for multiple study sites worldwide.</p>
            </li>
            <li>
                <p>Patch generation from PlanetScope imagery.</p>
            </li>
            <li>
                <p>Optional integration of Sentinel-2 and Landsat data.</p>
            </li>
            <li>
                <p>Dataset merging across different sites.</p>
            </li>
            <li>
                <p>Model training and fine-tuning.</p>
            </li>
            <li>
                <p>Prediction on new areas without reference labels.</p>
            </li>
            <li>
                <p>Google Colab and Google Drive integration.</p>
            </li>
        </ul>
        <hr>
        <h2>Input Data</h2>
        <h3>Required</h3>
        <p>For each study site, the user must provide:</p>
        <ul>
            <li>
                <p><strong>PlanetScope predictors</strong> (<code inline="">*_predictors.tif</code>)</p>
            </li>
            <li>
                <p><strong>Ground truth polygons</strong> (<code inline="">*_polygons.gpkg</code>)</p>
            </li>
        </ul>
        <p>Ground truth masks contain three classes:</p>
        <table>
            <thead>
                <tr>
                    <th>Value</th>
                    <th>Meaning</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>0</td>
                    <td>Non-burned area</td>
                </tr>
                <tr>
                    <td>1</td>
                    <td>Burned area</td>
                </tr>
                <tr>
                    <td>255</td>
                    <td>Unmapped / ignored pixels</td>
                </tr>
            </tbody>
        </table>

        <h3>Optional</h3>
        <p>Additional predictors can be downloaded and included:</p>
        <ul>
            <li>
                <p>Sentinel-2 imagery</p>
            </li>
            <li>
                <p>Landsat imagery</p>
            </li>
        </ul>
        <hr>
        <h2>Workflow</h2>
        <p>The typical workflow consists of the following steps:</p>
        <ol>
            <li>
                <p>Prepare PlanetScope imagery and polygon labels.</p>
            </li>
            <li>
                <p>Optionally download Sentinel-2 and Landsat data.</p>
            </li>
            <li>
                <p>Generate training patches for each site.</p>
            </li>
            <li>
                <p>Merge patches from multiple sites into a single dataset.</p>
            </li>
            <li>
                <p>Train the U-Net model.</p>
            </li>
            <li>
                <p>Fine-tune an existing model if needed.</p>
            </li>
            <li>
                <p>Perform predictions on new areas of interest (AOIs).</p>
            </li>
        </ol>
        <hr>
        <h2>Prediction Workflow</h2>
        <p>To perform inference on a new area, the user only needs to provide:</p>
        <ul>
            <li>
                <p>AOI polygons;</p>
            </li>
            <li>
                <p>Input raster images.</p>
            </li>
        </ul>
        <p>No ground truth polygons are required for prediction.</p>
        <hr>
        <h2>Project Structure</h2>
        <h3><code inline="">data/</code></h3>
        <p>Contains all site-specific datasets and merged patch datasets.</p>
        <h3><code inline="">experiments/</code></h3>
        <p>Stores experiment configurations and outputs.</p>
        <h3><code inline="">models/final/</code></h3>
        <p>Contains final trained models.</p>
        <h3><code inline="">models/checkpoints/</code></h3>
        <p>Contains intermediate checkpoints saved during training.</p>
        <h3><code inline="">Predictions/</code></h3>
        <p>Stores generated prediction outputs.</p>
        <h3><code inline="">notebooks/</code></h3>
        <p>Contains all Google Colab notebooks:</p>
        <ul>
            <li>
                <p><code inline="">User_Satellite_Downloads.ipynb</code></p>
            </li>
            <li>
                <p><code inline="">Patch_creation.ipynb</code></p>
            </li>
            <li>
                <p><code inline="">Merging_patches.ipynb</code></p>
            </li>
            <li>
                <p><code inline="">Training.ipynb</code></p>
            </li>
            <li>
                <p><code inline="">Fine-tuning.ipynb</code></p>
            </li>
            <li>
                <p><code inline="">Prediction.ipynb</code></p>
            </li>
        </ul>
        <h3><code inline="">src/</code></h3>
        <p>Contains reusable Python functions and utility modules.</p>
        <h3><code inline="">Pre+Post_Downloads/</code></h3>
        <p>Stores downloaded satellite imagery.</p>
        <h3><code inline="">User's_Inputs/</code></h3>
        <p>Contains user-provided inputs:</p>
        <ul>
            <li>
                <p>AOI polygons;</p>
            </li>
            <li>
                <p>Raster images for prediction.</p>
            </li>
        </ul>
        <h3><code inline="">tensorboard/</code></h3>
        <p>Stores TensorBoard logs.</p>
        <hr>
        <h2>Computing Environment</h2>
        <p>The project is designed to run in:</p>
        <ul>
            <li>
                <p><strong>Google Colab</strong></p>
            </li>
            <li>
                <p><strong>Google Drive</strong></p>
            </li>
        </ul>
        <p>GPU acceleration is strongly recommended for training and fine-tuning.</p>
        <hr>
        <h2>Intended Use</h2>
        <p>This framework is intended for research and experimentation in burned area mapping using high-resolution
            satellite imagery.</p>
    </body>

    </html><!--EndFragment-->
</body>

</html>

---
| [Getting Started](https://github.com/EVMiasnikov/U-Net_for_burned_areas/wiki/1.-Getting-Started) →