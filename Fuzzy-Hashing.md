**Objective:** Determine the similarity between two different sets of malicious file samples. 


## Samples


![samples](https://user-images.githubusercontent.com/71106483/214457552-d16d5371-922e-4a64-8e92-977084c935be.PNG)


![lab1bsamples](https://user-images.githubusercontent.com/71106483/214457558-00395dac-1b73-4236-b80e-52091c10ca07.PNG)


## SSDeep

* Read about it here: https://ssdeep-project.github.io/ssdeep/index.html
* Generate fuzzy hashes with the first set of file samples: 

![command](https://user-images.githubusercontent.com/71106483/214457803-483a2118-4c4e-4024-bca5-e4a28836aff5.PNG)


![fuzzyhashesfile](https://user-images.githubusercontent.com/71106483/214457835-f358db5e-99c2-4f12-bab7-f62ca8c0e0aa.PNG)


* Compare the fuzzy hashes with the second set of file samples: 

![fuzzyhashcompareresultscommand](https://user-images.githubusercontent.com/71106483/214457909-24555f3c-62bc-49d0-ab7c-3e43f7077d2e.PNG)


![fuzzyhash_compare_command_results](https://user-images.githubusercontent.com/71106483/214457919-36a3da58-4b67-4724-9b3d-090d0f749ab6.PNG)


As you can see, results show the similarity percentage between the different file samples. Although it doesn't show the actual code differences, this is a helpful tool during the static analysis process. 
