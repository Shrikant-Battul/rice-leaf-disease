# Challenges Log
Format: Date | Challenge | What I found | Technique used | Why
Day1 | Brief says 'leaf blast' but dataset class is 'Leaf smut' | Brief text contradicts dataset | Trained on the dataset's actual labels, documented the mismatch | Labels in the data are the ground truth I can verify
Day1 | Data arrived as zips inside a zip; Leaf smut has 39 images not 40 | 119 images in total, not 120 | Extracted inner zips, adjusted assertions, documented the count | Brief numbers must match the data, not the other way round
Day1 | Image sizes vary and correlate with class (all Bacterial blight is 3081x897; other classes mixed, many small crops) | Possible shortcut learning on size and background | To be tested: compare resize strategies, check accuracy per image size | A model must learn the disease, not the photo format
Single 5-fold split suggested augmentation gains of 2-3 images that vanished over 10 repeated grouped splits | Repeated grouped CV with paired comparisons on identical splits | One split on 96 images is too noisy to rank small differences
