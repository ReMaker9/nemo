
test('Search Engine test',
  executable('test-nemo-search-engine',
    [ 'test-nemo-search-engine.c' ],
    include_directories: [ rootInclude, ],
    dependencies: [ gtk, nemo_private ],
  ),
  args: []
)

test('Directory Async test',
  executable('test-nemo-directory-async',
    [ 'test-nemo-directory-async.c' ],
    include_directories: [ rootInclude, ],
    dependencies: [ gtk, nemo_private ],
  ),
  args: []
)

test('Copy test',
  executable('test-nemo-copy',
    [ 'test-copy.c', 'test.c' ],
    include_directories: [ rootInclude, ],
    dependencies: [ gtk, nemo_private ],
    c_args: nemo_definitions,
  ),
  args: []
)

test('Content Search test',
  executable('test-nemo-search-content',
    [ 'test-nemo-search-content.c' ],
    include_directories: [ rootInclude, ],
    dependencies: [ gtk, nemo_private ],
  ),
  args: []
)

test('Text viewers',
  executable('test-nemo-text-viewers',
    'test-nemo-text-viewers.c',
    include_directories: [ rootInclude ],
    dependencies: [ gio_unix, nemo_private ],
  ),
  depends: nemo_test_schemas,
  env: [
    'GSETTINGS_BACKEND=memory',
    'GSETTINGS_SCHEMA_DIR=' + join_paths(meson.project_build_root(), 'libnemo-private'),
  ],
)
