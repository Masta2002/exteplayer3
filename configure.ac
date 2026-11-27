AC_PREREQ([2.69])
dnl the version is EXTEPLAYER3_VERSION of include/version.h (the version of
dnl the EPLAYER3_EXTENDED start message), read when autoconf runs
AC_INIT([exteplayer3],
        m4_esyscmd_s([sed -n 's/^#define EXTEPLAYER3_VERSION \([0-9][0-9]*\).*/\1/p' include/version.h]),
        [oe-alliance])
AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_MACRO_DIR([m4])

AM_INIT_AUTOMAKE([1.11 foreign no-define subdir-objects -Wall -Werror tar-pax])
m4_ifdef([AM_SILENT_RULES], [AM_SILENT_RULES([yes])])

AC_PROG_CC
AM_PROG_CC_C_O
AC_LANG([C])

# ---------------------------------------------------------------------------
# Dependencies: the player uses only FFmpeg and the C library. FFmpeg's own
# dependencies (OpenSSL, libxml2, librtmp, libbluray, zlib ...) come with its
# shared libraries.
# ---------------------------------------------------------------------------
PKG_CHECK_MODULES([FFMPEG], [libavformat libavcodec libavutil libswresample libswscale])

# Common system libs
AC_CHECK_LIB([pthread], [pthread_create], [PTHREAD_LIBS="-lpthread"], [PTHREAD_LIBS=""])
AC_CHECK_LIB([m],       [sin],            [LIBM_LIBS="-lm"],         [LIBM_LIBS=""])
AC_CHECK_LIB([dl],      [dlopen],         [DL_LIBS="-ldl"],          [DL_LIBS=""])
AC_SUBST([PTHREAD_LIBS])
AC_SUBST([LIBM_LIBS])
AC_SUBST([DL_LIBS])

# ---------------------------------------------------------------------------
# Optional: DreamNextGen build (AMlogic dreamone/dreamtwo)
#   - video through VIDEO_SET_FRAME of video0 (output/dream_video.c)
#   - audio through the dreamaudio device (output/linuxdvb_mipsel.c)
# ---------------------------------------------------------------------------
AC_ARG_ENABLE([dreamnextgen],
    [AS_HELP_STRING([--enable-dreamnextgen],
        [Build DreamNextGen (AMlogic dreamone/dreamtwo) backend @<:@default=no@:>@])],
    [enable_dreamnextgen=$enableval], [enable_dreamnextgen=no])

if test "x$enable_dreamnextgen" = "xyes"; then
    AC_DEFINE([HAVE_DREAMNEXTGEN], [1], [Build dreamone/dreamtwo backend])
fi
AM_CONDITIONAL([HAVE_DREAMNEXTGEN], [test "x$enable_dreamnextgen" = "xyes"])

# ---------------------------------------------------------------------------
# Optional: flv2mpeg4 converter (on by default — matches legacy build)
# ---------------------------------------------------------------------------
AC_ARG_ENABLE([flv2mpeg4],
    [AS_HELP_STRING([--disable-flv2mpeg4], [Disable flv→mpeg4 converter])],
    [enable_flv2mpeg4=$enableval], [enable_flv2mpeg4=yes])
if test "x$enable_flv2mpeg4" = "xyes"; then
    AC_DEFINE([HAVE_FLV2MPEG4_CONVERTER], [1], [Build flv2mpeg4 converter])
fi

# ---------------------------------------------------------------------------
# Largefile + sane defaults
# ---------------------------------------------------------------------------
AC_DEFINE([_FILE_OFFSET_BITS],   [64], [Largefile])
AC_DEFINE([_LARGEFILE64_SOURCE], [1],  [Largefile64])
AC_DEFINE([_LARGEFILE_SOURCE],   [1],  [Largefile])
AC_DEFINE([AUDIO_GET_PTS], [_IOR('o', 19, __u64)],
          [linux/dvb/audio.h has AUDIO_GET_PTS up to Linux 4.17 only])

AC_CONFIG_HEADERS([config.h])
AC_CONFIG_FILES([Makefile])
AC_OUTPUT

AC_MSG_NOTICE([])
AC_MSG_NOTICE([  exteplayer3 ${PACKAGE_VERSION}])
AC_MSG_NOTICE([    dreamnextgen      : ${enable_dreamnextgen}])
AC_MSG_NOTICE([    flv2mpeg4         : ${enable_flv2mpeg4}])
AC_MSG_NOTICE([])
