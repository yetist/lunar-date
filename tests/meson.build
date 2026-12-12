test_localedir = join_paths(meson.project_build_root(), 'po')

t=executable('testing',
  sources : 'testing.c',
  c_args : '-DTEST_LOCALEDIR="@0@"'.format(test_localedir),
  dependencies : liblunar_date_deps,
  install : false,
)

test('lunar-date-testing', t)
