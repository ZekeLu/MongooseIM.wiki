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
                "name":"测试项目",
                "admin": {"phone":"+8613411111111", "name": "test_name"},
                "city":"101280601",
                "background":"1bbbec57b4164a6d904b37d65e11d07b",
                "work_url":"{\"attendance\": \"http://127.0.0.1:8081/Attendance.html\",\"qrcode\": \"http://127.0.0.1:61/Qrcode/Create\"}"
            },
            "camera":{  
                "ip":"192.168.1.190",
                "port":"8000",
                "username":"admin",
                "password":"aft123456",
                "description":"1号位置摄像头"
            },
            "jobs":[  
                {  
                    "name":"项目经理",
                    "lft":"1",
                    "rgt":"8",
                    "depth":"1",
                    "department":"领导班子",
                    "department_level":"1",
                    "department_id":"1",
                    "users":[  
                        {"phone":"+8613411111111", "name": "test_name"}
                    ]
                },
                {  
                    "name":"业务部部长",
                    "lft":"2",
                    "rgt":"5",
                    "depth":"2",
                    "department":"业务部",
                    "department_level":"2",
                    "department_id":"2",
                    "users":[  
                        {"phone":"+8613411111111", "name": "test_name"}
                    ]
                },
                {  
                    "name":"工程部部长",
                    "lft":"6",
                    "rgt":"7",
                    "depth":"2",
                    "department":"工程部",
                    "department_level":"2",
                    "department_id":"3",
                    "users":[  
                        {"phone":"+8613411111111", "name": "test_name"}
                    ]
                },
                {  
                    "name":"业务员",
                    "lft":"3",
                    "rgt":"4",
                    "depth":"3",
                    "department":"业务部",
                    "department_level":"2",
                    "department_id":"2",
                    "users":[  
                        {"phone":"+8613411111111", "name": "test_name"}
                    ]
                }
            ]
        }
        ```

        + you must upload background image to OSS use `mmserl` and then give the id value to project `background` (type=3)
        + job left and right value base on [MPTT](https://www.sitepoint.com/hierarchical-data-database-2/)
       

    + return
        - status code `200` and message `done!` means success
        - otherwise means failed
- append
    + method  
        post data to `http://domain:8082/import`
    + headers
        + `Content-Type: application/json`
        + `token: ${upload_secret}`  
            `${upload_secret}` means your `upload_secret` setting in MongooseIM config
        + `is_append: 1`
    + body

        ```json
        [{
            "project_id":"1",
            "organization": "143",
            "user":
            {
                "name": "test",
                "phone": "+8613411111111"
            }
        },
        {
            "project_id":"1",
            "organization": "143",
            "user":
            {
                "name": "test",
                "phone": "+8613411111111"
            }
        }]
        ```