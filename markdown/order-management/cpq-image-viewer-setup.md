---
title: Set up the Image Viewer
description: Add featured images to supported fields so that users can view them in a media carousel on your layout.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-image-viewer-setup.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 3
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up the Image Viewer

Add featured images to supported fields so that users can view them in a media carousel on your layout.

## Before you begin

A layout must exist that includes a field with a supported display type. Supported types are static image, product picker, and picklist fields.

The images in a viewer must be the same size. If they are not, the thumbnails and featured image do not align.

The images must have a high enough resolution to fill the viewer window. Low-resolution images are enlarged and appear pixelated or distorted when selected as the featured image.

Role required:

## About this task

A ServiceNow CPQ admin can add featured images to supported fields using the Image Viewer. Users view these images in a media carousel. Images display in the order listed in the Image Viewer settings, from top to bottom. The name of the field does not affect the display order.

Avoid large or high-resolution images where possible. They increase the render time for the image viewer.

## Procedure

1.  Set up the Image Viewer for the type of field that you want to use.

    -   For a static image field:

        1.  Open the layout where you want to add the Image Viewer.
        2.  Hover over the field, and then click the gear icon.
        3.  Open the raw value menu, and then add the following code. Replace the placeholder text with your values.

            \[Omitted image "cpq-image-viewer-raw-value.png"\] Alt text: Static images code

            Set `carouselEnabled` to true or false. It is false by default.

            ```
            "featureImageSettings": {
                  "additionalImages": Array<FeatureImage>,
                  "carouselEnabled": boolean
              }
            ```

            Each item in `Array<FeatureImage>` uses this format:

            ```
            FeatureImage = {
              "src": string,
              "alt"?: string,
              "label"?: string,
            }
            ```

        4.  Select **Save**, and then deploy the blueprint.
    -   For a product picker field:

        1.  Select your product picker field.
        2.  Select the **Option Fields** tab.
        3.  Click **+ Add**.
            -   Set the **Field Type** to **Text**.
            -   Set the **Product List Property** to **Product Extended**.
        4.  Create one Text field for each image to include in the Image Viewer.

            **Note:** To display alt text or a label, create additional fields for each type. These fields are not required.

            \[Omitted image "cpq-image-viewer-product-picker-fields.png"\] Alt text: Product picker setup

        5.  Select the **Bulk Actions** tab.
        6.  Select **Add New Action**.
        7.  Select the **Determined Action** type.
        8.  Enter a bulk action name.
        9.  Select all of the fields that you added for your Image Viewer.

            \[Omitted image "cpq-image-viewer-product-picker-bulk-action-1.png"\] Alt text: Product picker bulk action setup

        10. Click **Save**.
        11. Enter the URL for each image on the **Bulk Actions** tab. Enter label and alt text as well, if needed.

            \[Omitted image "cpq-image-viewer-product-picker-bulk-action-2.png"\] Alt text: Bulk action configuration for the image viewer

        12. Click **Save**.
        13. Open a layout that includes the product picker field.
        14. Hover over the field, and then click the gear icon.
        15. Turn on **Enable Image Viewer**.
        16. Expand the **Image Viewer Settings** section.
        17. Select the text fields that you created for Image URL, Alt Text, and Label. Alt Text and Label are optional.
        18. Click **+ Add**, and then repeat the previous step for each image to include.

            \[Omitted image "cpq-image-viewer-settings.png"\] Alt text: Image viewer settings

        19. Click **Save**, and then deploy the blueprint.
    -   For a picklist field:

        1.  Open the picklist field.
        2.  Select the **Picklist Extension** tab.
        3.  Click **Import Data**.
        4.  Create a CSV file that includes the following columns:
            -   `value`
            -   `imageUrl`. Enter a valid URL for the image to display. Create an `imageUrl` column for each image to include in the Image Viewer.
            -   `imageLabel` \(optional\)
            -   `imageAltText` \(optional\)

                \[Omitted image "cpq-image-viewer-picklist-csv.png"\] Alt text: CSV file with imageUrl, imageLabel, and imageAltText columns

        5.  Import the CSV file.
        6.  Click **Column Mapping**.
        7.  For each field that you added, select the mapping menu, and then select the column name under the Extension mapping section.

            \[Omitted image "cpq-image-viewer-picklist-column-mapping.png"\] Alt text: Picklist extension mapping

        8.  Select **Save Mapping**.
        9.  Open a layout that includes the picklist field.
        10. Hover over the field, and then click the gear icon.
        11. Turn on **Enable Image Viewer**.
        12. Expand the **Image Viewer Settings** section.
        13. Select the picklist extension fields that correspond to Image URL, Alt Text, and Label. Alt Text and Label are optional.
        14. Click **+ Add**, and then repeat the previous step for each image to include.

            \[Omitted image "cpq-image-viewer-picklist-field-properties.png"\] Alt text: Image viewer settings for a picklist field

        15. Select **Save**, and then deploy the blueprint.

## Result

On the layout, users can hover over an image to see the expand icon. Clicking the icon opens the image view in a dialog box. Users move between images with the arrow buttons or by clicking the thumbnails in the viewer. The carousel displays any label and alt text that you provide.

The images do not align or appear distorted. Confirm that all images in the viewer are the same size and have a high enough resolution.

