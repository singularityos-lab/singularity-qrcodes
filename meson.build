project('singularity-qrcodes', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-qrcodes"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep = dependency('sit-1', version: '>= 4.16')
  gee_dep = dependency('gee-0.8')
  json_dep = dependency('json-glib-1.0')
  gio_dep = dependency('gio-2.0')
  giounix_dep = dependency('gio-unix-2.0')
  cairo_dep = dependency('cairo')
  pixbuf_dep = dependency('gdk-pixbuf-2.0')
  gst_dep = dependency('gstreamer-1.0')
  gstapp_dep = dependency('gstreamer-app-1.0')
  gstvideo_dep = dependency('gstreamer-video-1.0')
  posix_dep = meson.get_compiler('vala').find_library('posix')
  m_dep = meson.get_compiler('c').find_library('m', required: false)
  zbar_dep = dependency('zbar', required: false)
  if not zbar_dep.found() and not get_option('qr').disabled()
    if meson.get_compiler('c').links('int zbar_image_scanner_create(void); int main(void) { return zbar_image_scanner_create() == 0; }',
        args: ['-l:libzbar.so.0'], name: 'zbar runtime library')
      zbar_dep = declare_dependency(include_directories: include_directories('legacy/third_party/zbar'),
        link_args: ['-l:libzbar.so.0'])
    elif get_option('qr').enabled()
      error('ZBar was requested but neither its development files nor libzbar.so.0 were found')
    endif
  endif

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  core_sources = files(
    'legacy/src/format.vala',
    'legacy/src/content.vala',
    'legacy/src/payload.vala',
  )

  encoder_sources = files(
    'legacy/src/barcode.vala',
    'legacy/src/render.vala',
  )

  vala_args = []
  link_with = []
  if zbar_dep.found()
    qr_bridge = static_library('qr-bridge', 'legacy/src/qr-bridge.c',
      dependencies: [dependency('glib-2.0'), zbar_dep])
    scan_sources = files('legacy/src/scan.vala')
    link_with += qr_bridge
    vala_args += ['--vapidir=' + meson.current_source_dir() / 'legacy/vapi', '--pkg=qrbridge']
  else
    scan_sources = files('legacy/src/scan-missing.vala')
  endif

  executable('singularity-qrcodes',
    core_sources + encoder_sources + scan_sources + files(
      'legacy/src/history.vala',
      'legacy/src/batch.vala',
      'legacy/src/contacts.vala',
      'legacy/src/portal.vala',
      'legacy/src/network.vala',
      'legacy/src/camera.vala',
      'legacy/src/view.vala',
      'legacy/src/picker.vala',
      'legacy/src/window.vala',
      'legacy/src/search.vala',
      'legacy/src/agent_intents.vala',
      'legacy/src/app.vala',
    ),
    vala_args: vala_args,
    include_directories: include_directories('legacy/src'),
    link_with: link_with,
    dependencies: [gtk_dep, gee_dep, json_dep, gio_dep, giounix_dep, cairo_dep, pixbuf_dep, gst_dep, gstapp_dep, gstvideo_dep, posix_dep, m_dep, libsingularity_dep],
    install: true
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-qrcodes', check: true)
  custom_target('singularity-qrcodes',
    output: 'singularity-qrcodes',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-qrcodes', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-qrcodes',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

install_data('data/icons/hicolor/symbolic/apps/qrcodes-code-symbolic.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'symbolic' / 'apps'
)

install_data('data/dev.sinty.qrcodes.search.ini',
  rename: 'dev.sinty.qrcodes.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

install_data('data/dev.sinty.qrcodes.scan-image.ini',
  install_dir: get_option('datadir') / 'singularity' / 'files-actions'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.qrcodes.service.in',
  output: 'dev.sinty.qrcodes.service',
  configuration: service_conf,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.qrcodes.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.qrcodes.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.qrcodes.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.qrcodes.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.qrcodes.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
      'data/icons/iride/layers/014.svg',
      'data/icons/iride/layers/015.svg',
      'data/icons/iride/layers/016.svg',
      'data/icons/iride/layers/017.svg',
      'data/icons/iride/layers/018.svg',
      'data/icons/iride/layers/019.svg',
      'data/icons/iride/layers/020.svg',
      'data/icons/iride/layers/021.svg',
      'data/icons/iride/layers/022.svg',
      'data/icons/iride/layers/023.svg',
      'data/icons/iride/layers/024.svg',
      'data/icons/iride/layers/025.svg',
      'data/icons/iride/layers/026.svg',
      'data/icons/iride/layers/027.svg',
      'data/icons/iride/layers/028.svg',
      'data/icons/iride/layers/029.svg',
      'data/icons/iride/layers/030.svg',
      'data/icons/iride/layers/031.svg',
      'data/icons/iride/layers/032.svg',
      'data/icons/iride/layers/033.svg',
      'data/icons/iride/layers/034.svg',
      'data/icons/iride/layers/035.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

if get_option('legacy_vala')
  fixtures = meson.current_source_dir() / 'legacy/tests' / 'fixtures'
  core_deps = [gio_dep, gee_dep]

  content_test = executable('content-test', core_sources + files('legacy/tests/content_test.vala'),
    dependencies: core_deps)
  test('content', content_test)

  payload_test = executable('payload-test', core_sources + files('legacy/tests/payload_test.vala'),
    dependencies: core_deps)
  test('payload', payload_test)

  render_test = executable('render-test', core_sources + encoder_sources + files('legacy/tests/render_test.vala'),
    dependencies: core_deps + [cairo_dep, m_dep, libsingularity_dep])
  test('render', render_test)

  barcode_test = executable('barcode-test', core_sources + encoder_sources + files('legacy/tests/barcode_test.vala'),
    dependencies: core_deps + [cairo_dep, m_dep, libsingularity_dep])
  test('barcode', barcode_test)

  contacts_test = executable('contacts-test', core_sources + files('legacy/src/contacts.vala', 'legacy/tests/contacts_test.vala'),
    dependencies: core_deps)
  test('contacts', contacts_test, args: [fixtures])

  batch_test = executable('batch-test', core_sources + files('legacy/src/batch.vala', 'legacy/tests/batch_test.vala'),
    dependencies: core_deps)
  test('batch', batch_test)

  history_test = executable('history-test', files('legacy/src/history.vala', 'legacy/tests/history_test.vala'),
    dependencies: core_deps + [json_dep, posix_dep])
  test('history', history_test)

  network_test = executable('network-test', core_sources + files('legacy/src/network.vala', 'legacy/tests/network_test.vala'),
    dependencies: core_deps)
  test('network', network_test)

  dbus_daemon = find_program('dbus-daemon', required: false)
  if dbus_daemon.found()
    nm_test = executable('nm-test', core_sources + files('legacy/src/network.vala', 'legacy/tests/nm_test.vala'),
      dependencies: core_deps)
    test('nm', nm_test, timeout: 60)
  endif

  if zbar_dep.found()
    roundtrip_test = executable('roundtrip-test', core_sources + encoder_sources + scan_sources + files('legacy/src/batch.vala', 'legacy/tests/roundtrip_test.vala'),
      vala_args: vala_args,
      include_directories: include_directories('legacy/src'),
      link_with: link_with,
      dependencies: core_deps + [cairo_dep, m_dep, pixbuf_dep, gtk_dep, libsingularity_dep])
    test('roundtrip', roundtrip_test, args: [meson.current_build_dir()], timeout: 120)
  endif
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
