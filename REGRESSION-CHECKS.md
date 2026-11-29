# Regression checks

## Syllabus lookup accepts more semester formats

Compare a lookup for semester four with one for 4-sem using the same syllabus collection. Both should select semester four. [Original change](https://github.com/keshavjangid0229-source/campusgpt-google/commit/1b1de9001e2d10a74c4398dedf0ddb695721b781)

## Syllabus retrieval follows the requested semester

Load material for two semesters and request one by number. Check that the retrieved material belongs to that semester. [Original change](https://github.com/keshavjangid0229-source/campusgpt-google/commit/c0eaaf0a319911fc9b57ea2fb2c52bec70e41bdb)

## Scanned syllabus PDFs can be read

In an OCR-enabled deployment, ingest an image-only syllabus page with a distinctive course name and search for that name. [Original change](https://github.com/keshavjangid0229-source/campusgpt-google/commit/51a4c946188c6adb25fd82df220fec2f8b0a7096)

## Guest chat restores the last conversation

Start a guest conversation, reload the same browser and confirm that the most recent conversation is available. [Original change](https://github.com/keshavjangid0229-source/campusgpt-google/commit/edf9dc57163fad3bfdc2ab947db61c3f9ecc9ca7)

## Chat input stays separate from administrative permissions

Review the chat handler and its model call together. Confirm that the administrative flag comes from the server-side permission decision. [Original change](https://github.com/keshavjangid0229-source/campusgpt-google/commit/9c956ee0d8d130de451101f99fe1b04e1f3bfe31)
