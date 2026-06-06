# cookie - Spook and Yow (Zippy quotes).
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-cookie VERSION 1.17 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_cookie "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME cookie
  VERSION 1.17
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    cookie1.elc spook.elc yow.elc

  DATA_FILES yow.lines spook.lines
  DATA_DEST "."
)
