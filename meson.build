# SPDX-License-Identifier: MIT
# Copyright © 2021 Intel Corporation

project(
  'glu',
  ['c', 'cpp'],
  version : '9.0.3',
  meson_version : '>= 0.52.0',
  license : 'SGI-B-1.1 AND SGI-B-2.0 AND MIT',
  default_options : ['default_library=both', 'b_ndebug=if-release']
)

if get_option('debug')
  add_project_arguments('-DDEBUG', language : ['c', 'cpp'])
endif

gl_provider = get_option('gl_provider')

if gl_provider == 'auto'
  gl_provider = host_machine.system() == 'darwin' ? 'applegl' : 'glvnd'
endif

if gl_provider == 'glvnd'
  gl_provider = 'opengl'
endif

provider_args = []
if gl_provider == 'applegl'
  provider_args += '-DGLU_USE_APPLEGL'
  dep_gl = dependency('appleframeworks', modules : ['OpenGL'])
elif gl_provider == 'gl'
  dep_gl = dependency('gl', method : 'pkg-config')
else
  dep_gl = dependency(gl_provider)
endif

add_project_arguments(provider_args, language : ['c', 'cpp'])

inc_include = include_directories('include')

subdir('src')

install_headers(
  'include/GL/glu.h',
  subdir : 'GL',
)

deps = []
if dep_gl.type_name() == 'pkgconfig'
  deps += dep_gl
endif

pkgconf = import('pkgconfig')
pkgconf.generate(
  libglu,
  name : 'glu',
  description : 'Mesa OpenGL Utility Library',
  requires : deps,
  extra_cflags : provider_args
)
