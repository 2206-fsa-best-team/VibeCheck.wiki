# Here is a brief run down of how we implemented Google's Cloud Vision API. 

## First we set up our environment by following these [instructions](https://cloud.google.com/vision/docs/setup)
Next, we installed the correct client library for our app by following these [instructions](https://cloud.google.com/vision/docs/libraries)

Luckily, the instructions for implementing Optical Character Recognition (OCR) via the Cloud Vision API are pretty clear, those can be found [here](https://cloud.google.com/vision/docs/handwriting)

## The goal of using GCV
We wanted to facilitate the users being able to upload a journal entry from a handwritten document (most likely a personal journal they had written in the past). Cloud Vision's OCR feature seemed like just the tool to allow us to implement this functionality. 

We needed to: get an image from the user to GCV, then return text from GCV and highlight any miss-read words to the user for review.

## Getting an image to Cloud Vision API
We used [react-webcam](https://www.npmjs.com/package/react-webcam) to get a picture from the user. This image comes as a base64 encoded string.

Then we used [base64-img](https://www.npmjs.com/package/base64-img) to convert that string to a .webp file.

We could then pass that file location to the Cloud Vision Client for OCR.

## Highlighting low Confidence words
When Cloud Vision receives an image file it returns a large object full of great info. We want two pieces of this info: all the individual words, and their confidence scores.

Cloud Vision assigns a confidence score to every word it detects which shows how confident it is that the word is what was written on the page.

We wanted to use that score to highlight for our users words that Cloud Vision might have gotten wrong so that they could manually correct them. 

We did this by running a chain of forEach loops on the chain of keys in the returned object that would lead to the individual words (Page -> Blocks -> Paragraphs -> Words) we then took each word with a confidence value less than our threshold and added *s to the beginning and end of it. Then we concatenated the words into one long string

Using [react-highlight-within-textarea](https://www.npmjs.com/package/react-highlight-within-textarea) we show an input field to the user where all the low confidence words (marked with *s) are highlighted. This allows users to manually review the areas of the text most likely to contain mistakes. 