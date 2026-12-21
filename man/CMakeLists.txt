include(GNUInstallDirs)
install(FILES
  spider_clamp.1
  spider_id.1
  spider_image_compare.1
  spider_tia.1
  DESTINATION "${CMAKE_INSTALL_MANDIR}/man1"
)

if(WIN32)
  install(FILES
    spider.cmd.1
    DESTINATION "${CMAKE_INSTALL_MANDIR}/man1"
  )
endif()

if(NOT MSVC)
  install(FILES
    spider.1
    DESTINATION "${CMAKE_INSTALL_MANDIR}/man1"
  )
endif()

if(SPIDER_BUILD_WORKBENCH)
  install(FILES
    spider_workbench.1
    DESTINATION "${CMAKE_INSTALL_MANDIR}/man1"
  )
endif()
