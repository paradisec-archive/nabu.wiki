The architecture of the system is given in the diagram at https://github.com/nabu-catalog/nabu/blob/master/doc/workflow.pdf .

## Input into PARADISEC

* metadata can be imported from METS (Metadata Encoding and Transmission Standard) files http://en.wikipedia.org/wiki/METS either per item or per collection; we will create example files which can be adapted by the user

* metadata will be extracted from the audio or video essence files mostly to gain encoding metadata, but possibly also ID3 tags and similar semantic metadata

* metadata for items and collections will be completed manually

* the essence files will be held in specific locations where the PARADISEC catalog can access them both for Web preview and to pull from the archive


## Export from PARADISEC

* metadata for a collection can be exported to a METS file for storage with the archived audio, video and other essence files

* specific metadata is also exported to an imp.xml file which is required for the sealing process to BWF and XMF


## Audio and video handling

* audio and video is provided in diverse formats and converted to MP4 and MP3 by external company

* MP4 is converted to shorter MP4 and WebM extract for Web publishing

* MP3 is converted to shorter MP3 and Ogg Vorbis extract for Web publishing

* imp.xml file and MP3 are used to seal audio to BWF file, and with MP4 to seal video to MXF file

* BWF and MXF and METS files are archived

* Web MP4, WebM, MP3 and Ogg Vorbis file are served on Web server


## Notifications and Tracking

* PARADISEC catalog only track of what processes have started/finished and offers a REST API Web service to provide such notifications