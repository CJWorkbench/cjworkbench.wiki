### To delete all lesson data from your dev machine

```
$ bin/dev python ./manage.py shell  # to launch a shell
>>> from server.models import Workflow
>>> [wf.delete() for wf in Workflow.objects.filter(lesson_slug__isnull=False)]
```