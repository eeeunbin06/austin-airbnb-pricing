# austin-airbnb-pricing

# Predicting Airbnb Prices in Austin for Hosts

Ester Choi and Jeewon Kim  
I 310D: Introduction to Human-Centered Data Science

## Project overview

We used Austin Airbnb listing characteristics to predict advertised nightly
prices. We compared linear regression with a baseline that predicts the same
average price for every listing. We also examined which features mattered most
and how prediction errors varied by room type and ZIP code.

## Dataset

We used the September 17, 2026 Austin listings file from Inside Airbnb.
The original dataset contained 11,111 listings. After removing listings
without a usable nightly price, 10,005 remained for analysis.

[Download the Austin listings file used in this project]([listings.csv.gz](https://github.com/user-attachments/files/36186015/listings.csv.gz)
)


## How to run the notebook

1. Download the `.ipynb` file from this repository.
2. Open Google Colab, select **File → Upload notebook**, and choose the file.
3. Download `listings.csv.gz` using the dataset link above. Keep it compressed.
4. In Colab, open the **Files** panel on the left and upload `listings.csv.gz`.
   The notebook reads the file from `/content/listings.csv.gz`.
5. Select **Runtime → Run all**. The notebook includes a cell that installs LIME.

## Expected results

The notebook evaluates both models on 2,001 test listings. The mean-price
baseline has a mean absolute error (MAE) of $271.29 per night, and linear
regression reduces it to $199.67. Running the notebook also produces the
figures and tables used in the report and a LIME explanation for one listing.
