```
isDownloaded = retrieve(url);
if (isDownloaded)
  isValid = check(url);
  if (isValid)
    isPublished = publish(url);
    if (isPublished)
      SUCCESS doc published;
    else
      ERROR doc not published;
  else
    ERROR doc invalid;
else
  ERROR doc not downloaded;

if (any ERROR)
  ERROR orchestrator failed;
```