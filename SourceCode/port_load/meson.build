project('loadport', 'c',
  version : '0.1',
  license : 'GPL-3.0-or-later')

cc = meson.get_compiler('c')

# These arguments are only used to build the shared library
# not the executables that use the library.
lib_args = ['-DBUILDING_GEGLFILTER']

# On non-Windows systems, shared libraries need -fPIC.
if host_machine.system() != 'windows'
  lib_args += ['-fPIC']
endif

gegl = dependency('gegl-0.4', required : false)
if not gegl.found()
    gegl = dependency('gegl-0.5')
endif

gio = dependency('gio-2.0')

shlib = shared_library('loadport',
  'loadport.c',
  'gegl-op-utils-gio.c',
  'gegl-op-utils-gio.h',
  'gegl-op-utils.h',
  'gegl-gio-private.h',
  'gegl-plugin.h',
  'config.h',
  c_args : lib_args,
  dependencies : [gegl, gio],
  name_prefix : '',
)

# Make this library usable as a Meson subproject.
stroke_dep = declare_dependency(
  include_directories: include_directories('.'),
  link_with : shlib)
