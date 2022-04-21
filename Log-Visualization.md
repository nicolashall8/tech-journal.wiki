## Create Index in Graylog
* In the top tab, go to `System > Indicies > Create index set`
* Authentication Index Example:
![index](https://user-images.githubusercontent.com/71106483/164365691-df73c1dc-7905-4d2d-bc09-5dc41ddcf345.PNG)

* Indexes organize specific messages to be stored and managed

## Create a Stream in Graylog
* In the top tab, go to `Streams > Create Stream`
* You can load the message you want in the stream by adding a test message to the `Message ID` field
* Authentication Stream Example: 
![streamexample](https://user-images.githubusercontent.com/71106483/164365954-f7ce5031-3755-4481-b410-999a27f65232.PNG)

* These rules will only filter messages that match the `facility_num` and `level` through this stream. Aka only authentication messages show up when this stream is enabled in the Graylog message search. 
* After creating a new stream, return to the main `Streams` page and select `Start Stream` to enable it

## Create Extractors in Graylog
* On the top tab, go to `System > Inputs > Select the input you want > Manage Extractors > select Get Started to create new extractor`
* Have a test message ready and select `Message ID`. Put in the test message and from there you can select extractions for certain fields like the message field for example. Furthermore, you can specify the extractor to only extract if the message matches a certain string. See examples below.
* SSH Extractors Examples: 
![extractor1](https://user-images.githubusercontent.com/71106483/164366779-c3150a07-7a86-47be-b6c9-a11f89306355.PNG)

![extractor2](https://user-images.githubusercontent.com/71106483/164366787-1f48a671-3845-44c0-a519-9fd3e744e3b6.PNG)

* This allows only the fields you want to see to be extracted from the SSH auth messages
* SSHD Grok Pattern Source: https://github.com/nxhack/logstash/blob/master/patterns/sshd




