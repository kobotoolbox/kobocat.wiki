1. Client `POST`s to `submission` endpoint
1. NGINX receives request and passes it to uWSGI
1. uWSGI invokes Django machinery, which invokes Django REST Framework, which calls
1. `XFormSubmissionApi.create()`, which calls
1. `create_instance_from_xml()`, which calls
1. `safe_create_instance()`, which calls
1. `create_instance()`, which calls
1. `save_submission()`, which calls
    1. `Instance.save()`, which calls, through a Django signal,
        1. `update_xform_instance_count()`
            * but the `defer_counting` attribute makes it `return` without doing anything
    1. `ParsedInstance.objects.get_or_create()`, which saves the submission in Mongo
    1. `update_xform_instance_count()`, directly, after having removed `defer_counting`, which
        * actually increments `num_of_submissions`