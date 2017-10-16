Like described in [[Master Plan AsTeRICS Ergo]] the plan for AsTeRICS-Ergo is to be able to use:
* **different functionalities ("Apps")**  
e.g. "Environmental Control" or "Augmentative and Alternative Communication (AAC)" 
* with **different input modalities**  
e.g. mouse, buttons or speech

This page describes the idea for a technical architecture to achieve this.

# Webapps
With issue https://github.com/asterics/AsTeRICS/issues/163 of the AsTeRICS-Repo there will be a new path/folder "webapps" for the AsTeRICS webserver. It will contain all "Apps" where each app has one specific functionality. Already existing Apps are:
* Current "AsTeRICS-Ergo" (Environmental Control)
* WebACS -> Web version of the AsTeRICS configuration suite
