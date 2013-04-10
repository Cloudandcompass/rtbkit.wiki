{

    "": {
        "description": "API for the Datacratic Banker Service"
    },
    "/ GET": {
        "description": "Get help on the available API commands",
        "path": "/",
        "verbs": [
            "GET"
        ]
    },
    "/ping GET": {
        "description": "availability request",
        "path": "/ping",
        "verbs": [
            "GET"
        ]
    },
    "/v1": {
        "description": "version 1 of API",
        "path": "/v1"
    },
    "/v1/accounts": {
        "description": "Operations on accounts",
        "path": "/accounts"
    },
    "/v1/accounts GET": {
        "arguments": {
            "requestParams": [
                {
                    "cppType": "int",
                    "defaultValue": "-1",
                    "description": "maximum depth to search (default unlimited)",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "maxDepth"
                },
                {
                    "cppType": "RTBKIT::AccountKey",
                    "defaultValue": "",
                    "description": "account name to look under (default empty which means return all accounts)",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "accountPrefix"
                }
            ],
            "result": "List of account names matching the given prefix"
        },
        "description": "List accounts that are in the banker",
        "path": "",
        "verbs": [
            "GET"
        ]
    },
    "/v1/accounts POST": {
        "arguments": {
            "requestParams": [
                {
                    "cppType": "RTBKIT::AccountType",
                    "description": "account type (spend or budget)",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "accountType"
                },
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account name to create x:y:z",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "accountName"
                }
            ],
            "result": "Representation of the added account"
        },
        "description": "Add a new account to the banker",
        "path": "",
        "verbs": [
            "POST"
        ]
    },
    "/v1/accounts/<accountName>": {
        "description": "operations on an individual account",
        "path": {
            "desc": "/<accountName>",
            "regex": "/([^/]*)"
        }
    },
    "/v1/accounts/<accountName> GET": {
        "arguments": {
            "resourceParams": [
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account to operate on",
                    "encoding": "URI encoded",
                    "location": "URI",
                    "name": "<account>"
                }
            ],
            "result": "Representation of the named account"
        },
        "description": "Return a representation of the given account",
        "path": "",
        "verbs": [
            "GET"
        ]
    },
    "/v1/accounts/<accountName>/balance POST,PUT": {
        "arguments": {
            "jsonParams": [
                {
                    "cppType": "RTBKIT::CurrencyPool",
                    "description": "amount to set balance to",
                    "encoding": "JSON",
                    "location": "Request Body"
                }
            ],
            "requestParams": [
                {
                    "cppType": "RTBKIT::AccountType",
                    "defaultValue": "0",
                    "description": "type of account for implicit creation (default no creation)",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "accountType"
                }
            ],
            "resourceParams": [
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account to operate on",
                    "encoding": "URI encoded",
                    "location": "URI",
                    "name": "<account>"
                }
            ],
            "result": "Account: Representation of the modified account"
        },
        "description": "Transfer budget from the parent such that account's balance amount matches the parameter",
        "path": "/balance",
        "verbs": [
            "POST",
            "PUT"
        ]
    },
    "/v1/accounts/<accountName>/budget POST,PUT": {
        "arguments": {
            "jsonParams": [
                {
                    "cppType": "RTBKIT::CurrencyPool",
                    "description": "amount to set budget to",
                    "encoding": "JSON",
                    "location": "Request Body"
                }
            ],
            "resourceParams": [
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account to operate on",
                    "encoding": "URI encoded",
                    "location": "URI",
                    "name": "<account>"
                }
            ],
            "result": "Status of the account after the operation"
        },
        "description": "Set a top level account's budget to match the given amount. ",
        "path": "/budget",
        "verbs": [
            "POST",
            "PUT"
        ]
    },
    "/v1/accounts/<accountName>/children GET": {
        "arguments": {
            "requestParams": [
                {
                    "cppType": "int",
                    "defaultValue": "0",
                    "description": "depth of children (default = 0)",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "depth"
                }
            ],
            "resourceParams": [
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account to operate on",
                    "encoding": "URI encoded",
                    "location": "URI",
                    "name": "<account>"
                }
            ],
            "result": "Array of names of child accounts"
        },
        "description": "Return a list of the children of a given account",
        "path": "/children",
        "verbs": [
            "GET"
        ]
    },
    "/v1/accounts/<accountName>/shadow POST,PUT": {
        "arguments": {
            "jsonParams": [
                {
                    "cppType": "RTBKIT::ShadowAccount",
                    "description": "Representation of the shadow account",
                    "encoding": "JSON",
                    "location": "Request Body"
                }
            ],
            "resourceParams": [
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account to operate on",
                    "encoding": "URI encoded",
                    "location": "URI",
                    "name": "<account>"
                }
            ],
            "result": "Account: Representation of the modified account"
        },
        "description": "Update a spend account's spend and commitments",
        "path": "/shadow",
        "verbs": [
            "POST",
            "PUT"
        ]
    },
    "/v1/accounts/<accountName>/subtree GET": {
        "arguments": {
            "requestParams": [
                {
                    "cppType": "int",
                    "defaultValue": "0",
                    "description": "depth of children (default = 0)",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "depth"
                }
            ],
            "resourceParams": [
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account to operate on",
                    "encoding": "URI encoded",
                    "location": "URI",
                    "name": "<account>"
                }
            ],
            "result": "Representation of the given subtree"
        },
        "description": "Return a representation of the given account and its children",
        "path": "/subtree",
        "verbs": [
            "GET"
        ]
    },
    "/v1/accounts/<accountName>/summary GET": {
        "arguments": {
            "requestParams": [
                {
                    "cppType": "int",
                    "defaultValue": "3",
                    "description": "maximum depth to traverse",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "maxDepth"
                }
            ],
            "resourceParams": [
                {
                    "cppType": "RTBKIT::AccountKey",
                    "description": "account to operate on",
                    "encoding": "URI encoded",
                    "location": "URI",
                    "name": "<account>"
                }
            ],
            "result": "AccountSummary: aggregation of the given account and its children"
        },
        "description": "Return the aggregated summary of the given account",
        "path": "/summary",
        "verbs": [
            "GET"
        ]
    },
    "/v1/summary GET": {
        "arguments": {
            "requestParams": [
                {
                    "cppType": "int",
                    "defaultValue": "3",
                    "description": "maximum depth to traverse",
                    "encoding": "URI encoded",
                    "location": "query string",
                    "name": "maxDepth"
                }
            ],
            "result": ""
        },
        "description": "Return the simplified summaries of all existing accounts",
        "path": "/summary",
        "verbs": [
            "GET"
        ]
    }

}