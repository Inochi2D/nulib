project('nulib', 'd', 'c', version: '0.4.10', meson_version: '>=1.4.0')

add_project_arguments('--defaultlib=', language: 'd')
add_project_link_arguments('--link-defaultlib-shared=false', language: 'd')

pkgc = import('pkgconfig')

# Dependencies
numem_dep = dependency('numem', fallback: ['numem', 'numem_dep'], required: true)
nurt_dep = dependency('nurt', fallback: ['nurt', 'nurt_dep'], required: true)

# Ensure we're compiling with the correct configs.
foreach cfg : nurt_dep.get_variable(internal: 'dc_configs').split(';')
	add_project_arguments('--conf='+cfg, language: 'd')
endforeach

all_deps = [numem_dep, nurt_dep]
all_pkgs = []

#------------------------------------------------------------------------------
# 									Nulib Core
#------------------------------------------------------------------------------
nulib_inc = include_directories('src/')
nulib_src = files(

	# nulib.collections
	'src/nulib/collections/internal/btree.d',
	'src/nulib/collections/internal/marray.d',
	'src/nulib/collections/internal/package.d',
	'src/nulib/collections/hashtable.d',
	'src/nulib/collections/map.d',
	'src/nulib/collections/ndarray.d',
	'src/nulib/collections/ndslice.d',
	'src/nulib/collections/package.d',
	'src/nulib/collections/set.d',
	'src/nulib/collections/smallvector.d',
	'src/nulib/collections/stack.d',
	'src/nulib/collections/vector.d',

	# nulib.conv
	'src/nulib/conv/algorithms/common.d',
	'src/nulib/conv/algorithms/eisel_lemire.d',
	'src/nulib/conv/algorithms/sdc.d',
	'src/nulib/conv/floating.d',
	'src/nulib/conv/integral.d',
	'src/nulib/conv/package.d',

	# nulib.data
	'src/nulib/data/serde.d',
	'src/nulib/data/sumtype.d',
	'src/nulib/data/tuple.d',
	'src/nulib/data/variant.d',

	# nulib.digest
	'src/nulib/digest/adler.d',
	'src/nulib/digest/crc.d',
	'src/nulib/digest/package.d',

	# nulib.io
	'src/nulib/io/stream/memstream.d',
	'src/nulib/io/stream/package.d',
	'src/nulib/io/stream/rw.d',

	# nulib.math
	'src/nulib/math/bitmanip.d',
	'src/nulib/math/fixed.d',
	'src/nulib/math/floating.d',
	'src/nulib/math/package.d',

	# nulib.memory
	'src/nulib/memory/endian.d',
	'src/nulib/memory/internal.d',
	'src/nulib/memory/package.d',
	'src/nulib/memory/shared_ptr.d',
	'src/nulib/memory/unique_ptr.d',
	'src/nulib/memory/weak_ptr.d',

	# nulib.text
	'src/nulib/text/unicode/package.d',
	'src/nulib/text/unicode/utf16.d',
	'src/nulib/text/unicode/utf32.d',
	'src/nulib/text/unicode/utf8.d',
	'src/nulib/text/ascii.d',
	'src/nulib/text/encoding.d',
	'src/nulib/text/package.d',
	'src/nulib/text/uni.d',

	# nulib
	'src/nulib/events.d',
	'src/nulib/package.d',
	'src/nulib/quark.d',
	'src/nulib/random.d',
	'src/nulib/string.d',
	'src/nulib/uri.d',
	'src/nulib/uuid.d',
)

nulib_lib = library(
	'nu',
	nulib_src,
	implicit_include_directories: false,
	include_directories: nulib_inc,
	dependencies: all_deps,
	install: true,
)
nulib_dep = declare_dependency(include_directories: nulib_inc, link_with: nulib_lib)
all_pkgs += {
	'name': 'nulib',
	'libraries': [nulib_lib],
	'subdirs': 'd/nulib',
	'description': 'NuLib standard library for D.',
	'install_srcdir': 'src/nulib',
	'install_dstdir': 'include/d/nulib'
}

# This is always built, all the addons will use it.
all_deps += nulib_dep




#------------------------------------------------------------------------------
# 									Nulib COM
#------------------------------------------------------------------------------
if get_option('com').enabled()
nulib_com_inc = include_directories('modules/com/src/')
nulib_com_src = files(

	# nulib.com
	'modules/com/src/hresult.d',
	'modules/com/src/package.d',
	'modules/com/src/unk.d',
	'modules/com/src/uuid.d',
)
nulib_com_lib = library(
	'nu.com',
	nulib_com_src,
	d_args: ['--mv=nulib.com=./'],
	implicit_include_directories: false,
	include_directories: [nulib_com_inc],
	dependencies: all_deps,
	install: true,
)

if meson.is_subproject()
	nulib_dep = declare_dependency(
		include_directories: nulib_com_inc, 
		link_with: nulib_com_lib, 
		dependencies: nulib_dep
	)
else
	nulib_com_dep = declare_dependency(include_directories: nulib_com_inc, link_with: nulib_com_lib)
	all_pkgs += {
		'name': 'nulib.com',
		'libraries': [nulib_com_lib],
		'subdirs': 'd/nulib/com',
		'description': 'NuLib standard library for D.',
		'install_srcdir': 'modules/com/src/',
		'install_dstdir': 'include/d/nulib/com/'
	}
endif
endif




#------------------------------------------------------------------------------
# 							    Nulib Compression
#------------------------------------------------------------------------------
if get_option('compression').enabled()
nulib_compression_inc = include_directories(
	'modules/compression/src/', 
	'modules/compression/z/src/',
	'modules/compression/z/include/'
)
nulib_compression_src = files(

	# nulib.com
	'modules/compression/src/zlib.d',
	'modules/compression/z/src/z.d',
	'modules/compression/z/include/miniz.c',
)
nulib_compression_lib = library(
	'nu.compression',
	nulib_compression_src,
	d_args: ['--mv=nulib.compression=./', '--mv=nulib.compression.internal=./'],
	implicit_include_directories: false,
	include_directories: nulib_compression_inc,
	dependencies: all_deps,
	d_module_versions: ['Have_nulib_compression_z'],
	install: true,
)

if meson.is_subproject()
	nulib_dep = declare_dependency(
		include_directories: nulib_compression_inc, 
		link_with: nulib_compression_lib,
		dependencies: nulib_dep
	)
else
	nulib_compression_dep = declare_dependency(
		include_directories: nulib_compression_inc, 
		link_with: nulib_compression_lib
	)
	all_pkgs += {
		'name': 'nulib.compression',
		'libraries': [nulib_compression_lib],
		'subdirs': 'd/nulib/compression',
		'description': 'NuLib standard library for D.',
		'install_srcdir': 'modules/compression/src/',
		'install_dstdir': 'include/d/nulib/compression/'
	}
endif
endif




#------------------------------------------------------------------------------
# 							    Nulib I/O
#------------------------------------------------------------------------------
if get_option('io').enabled()
nulib_io_inc = include_directories('modules/io/src/')
nulib_io_src = files(

	# nulib.io
	'modules/io/src/nulib/io/stream/file.d',
)
nulib_io_lib = library(
	'nu.io',
	nulib_io_src,
	implicit_include_directories: false,
	include_directories: nulib_io_inc,
	dependencies: all_deps,
	install: true,
)

if meson.is_subproject()
	nulib_dep = declare_dependency(
		include_directories: nulib_io_inc, 
		link_with: nulib_io_lib,
		dependencies: nulib_dep
	)
else
	nulib_io_dep = declare_dependency(
		include_directories: nulib_io_inc, 
		link_with: nulib_io_lib
	)
	all_pkgs += {
		'name': 'nulib.io',
		'libraries': [nulib_io_lib],
		'subdirs': 'd/nulib/io',
		'description': 'NuLib standard library for D.',
		'install_srcdir': 'modules/io/src/nulib/',
		'install_dstdir': 'include/d/nulib/'
	}
endif
endif




#------------------------------------------------------------------------------
# 							    Nulib System
#------------------------------------------------------------------------------
if get_option('system').enabled()
message('TODO: add nulib.system')
endif



#------------------------------------------------------------------------------
# 								   Installation
#------------------------------------------------------------------------------
if not meson.is_subproject()
	foreach pkg : all_pkgs
		pkgc.generate(
			name: pkg['name'],
			libraries: pkg['libraries'],
			subdirs: pkg['subdirs'],
			version: meson.project_version(),
			description: pkg['description'],
		)
		install_subdir(
			pkg['install_srcdir'], 
			install_dir: pkg['install_dstdir']
		)
	endforeach
endif