Welcome to the rikai-easyocr wiki!


```
Python 3.8.10 (default, May 19 2021, 11:01:55)
[Clang 10.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import easyocr
>>> reader = easyocr.Reader(['ch_sim','en']) # this needs to run only once to load the model into memory
CUDA not available - defaulting to CPU. Note: This module is much faster with a GPU.
Downloading detection model, please wait. This may take several minutes depending upon your network connection.
Downloading recognition model, please wait. This may take several minutes depending upon your network connection.
>>> result = reader.readtext('chinese.jpg')██████████████████| 100.0% Complete
>>> result
[([[86, 80], [134, 80], [134, 128], [86, 128]], '西', 0.6629583033293649), ([[189, 75], [469, 75], [469, 165], [189, 165]], '愚园路', 0.9623039316627005), ([[517, 81], [565, 81], [565, 123], [517, 123]], '东', 0.9932548686089291), ([[78, 126], [136, 126], [136, 156], [78, 156]], '315', 0.999992910975279), ([[514, 126], [574, 126], [574, 156], [514, 156]], '309', 0.9999620084121807), ([[79, 173], [125, 173], [125, 213], [79, 213]], 'W', 0.2336996358372403), ([[226, 170], [414, 170], [414, 220], [226, 220]], 'Yuyuan Rd。', 0.8949630587435853), ([[529, 173], [569, 173], [569, 213], [529, 213]], 'E', 0.5179032005942332)]
>>> reader.
reader.character                reader.device                   reader.model_lang               reader.readtextlang(            reader.setLanguageList(
reader.converter                reader.download_enabled         reader.model_storage_directory  reader.recognition_models       reader.setModelLanguage(
reader.detect(                  reader.getChar(                 reader.readtext(                reader.recognize(               reader.user_network_directory
reader.detector(                reader.lang_char                reader.readtext_batched(        reader.recognizer(
>>> from rikai.types import Image
>>> Image("chinese.jpg")
Image(uri=chinese.jpg)
>>> image = Image("chinese.jpg")
>>> reader.readtext(image.to_numpy())
[([[86, 80], [134, 80], [134, 128], [86, 128]], '西', 0.5710611278893829), ([[189, 75], [469, 75], [469, 165], [189, 165]], '愚园路', 0.9653108284909173), ([[517, 81], [565, 81], [565, 123], [517, 123]], '东', 0.9930314060243326), ([[78, 126], [136, 126], [136, 156], [78, 156]], '315', 0.9999932551025371), ([[514, 126], [574, 126], [574, 156], [514, 156]], '309', 0.9999613889857206), ([[79, 173], [125, 173], [125, 213], [79, 213]], 'W', 0.28851241280856144), ([[226, 170], [414, 170], [414, 220], [226, 220]], 'Yuyuan Rd。', 0.8875867727457992), ([[529, 173], [569, 173], [569, 213], [529, 213]], 'E', 0.5388420554609752)]
```