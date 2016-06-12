- import  
    + method  
        post data to http://domain:8082/import
    + headers
        + `Content-Type: application/json`
        + `token: ${upload_secret}`  
            `${upload_secret}` means your `upload_secret` setting in MongooseIM config
    + body

        ```json
        {  
            "project":{  
                "name":"test_project",
                "admin":"+861340000000",
                "city":"111111",
                "background":"afaafad",
                "work_url":"{\"attendance\": \"http://127.0.0.1:8081/Attendance.html\",\"qrcode\": \"http://127.0.0.1:61/Qrcode/Create\"}"
            },
            "jobs":[  
                {  
                    "name":"test_job1",
                    "lft":"1",
                    "rgt":"16",
                    "depth":"1",
                    "project":"1",
                    "department":"depart_name",
                    "department_level":"1",
                    "department_id":"1",
                    "users":[  
                        "+8613411111111",
                        "+8613422222222"
                    ]
                },
                {  
                    "name":"test_job2",
                    "lft":"2",
                    "rgt":"15",
                    "depth":"2",
                    "project":"1",
                    "department":"depart_name2",
                    "department_level":"2",
                    "department_id":"2",
                    "users":[  
                        "+8613433333333",
                        "+8613444444444"
                    ]
                }
            ]
        }
        ```

        + you must upload background image to OSS use `mmserl` and then give the id value to project `background`
        + job left and right value base on [MPTT](https://www.sitepoint.com/hierarchical-data-database-2/)
       

    + return
        - status code `200` and message `done!` means success
        - otherwise means failed