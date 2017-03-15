### CMakeLists.txt

Link to **dl** library (as well as the other dependencies for GameAnalytics as shown in the example) for Linux build: 

``` cmake
if(LINUX)
    target_link_libraries(${APP_NAME} 
        ${PROJECT_SOURCE_DIR}/proj.linux/libs/libcrypto.a 
        ${PROJECT_SOURCE_DIR}/proj.linux/libs/libcurl.a 
        ${PROJECT_SOURCE_DIR}/proj.linux/libs/libGameAnalytics.a 
        ${PROJECT_SOURCE_DIR}/proj.linux/libs/libssl.a
        dl
    )
endif(LINUX)
```

&nbsp;

[**NEXT &nbsp;→**](Using-the-SDK)