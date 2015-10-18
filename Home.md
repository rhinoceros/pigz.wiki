Welcome to the pigz wiki!

*** install on ubuntu 12.04:
'''
#zlib-1.2.8:

./configure; make test
make install prefix=/usr/local/zlib-1.2.8

#pigz-2.3.3

make CFLAGS="-I/usr/local/zlib-1.2.8/include/"
MAKEFILE relpalce -lz   with    /usr/local/zlib-1.2.8/lib/libz.a
'''




*** links:
[ https://github.com/madler/pigz/issues/15 ]


*** to resolve error on ubuntu 12.04:

root@ubuntu1204-manager0276-p-o:~/owangxn/pigz-2.3.3# make test
cc -O3 -Wall -Wextra   -c -o pigz.o pigz.c
pigz.c: In function ‘copymeta’:
pigz.c:3399:5: warning: ignoring return value of ‘chown’, declared with attribute warn_unused_result [-Wunused-result]
cc -O3 -Wall -Wextra   -c -o yarn.o yarn.c
cc -O3 -Wall -Wextra   -c -o try.o try.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/deflate.o zopfli/src/zopfli/deflate.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/blocksplitter.o zopfli/src/zopfli/blocksplitter.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/tree.o zopfli/src/zopfli/tree.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/lz77.o zopfli/src/zopfli/lz77.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/cache.o zopfli/src/zopfli/cache.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/hash.o zopfli/src/zopfli/hash.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/util.o zopfli/src/zopfli/util.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/squeeze.o zopfli/src/zopfli/squeeze.c
cc -O3 -Wall -Wextra   -c -o zopfli/src/zopfli/katajainen.o zopfli/src/zopfli/katajainen.c
cc -lz -o pigz pigz.o yarn.o try.o zopfli/src/zopfli/deflate.o zopfli/src/zopfli/blocksplitter.o zopfli/src/zopfli/tree.o zopfli/src/zopfli/lz77.o zopfli/src/zopfli/cache.o zopfli/src/zopfli/hash.o zopfli/src/zopfli/util.o zopfli/src/zopfli/squeeze.o zopfli/src/zopfli/katajainen.o -lpthread -lm
pigz.o: In function `outb_check':
pigz.c:(.text+0x5f1): undefined reference to `crc32'
pigz.c:(.text+0x64f): undefined reference to `adler32'
pigz.o: In function `deflate_engine':
pigz.c:(.text+0xd4d): undefined reference to `deflate'
pigz.o: In function `compress_thread':
pigz.c:(.text+0x1333): undefined reference to `deflateInit2_'
pigz.c:(.text+0x140f): undefined reference to `deflateSetDictionary'
pigz.c:(.text+0x15ef): undefined reference to `deflatePending'
pigz.c:(.text+0x1886): undefined reference to `crc32'
pigz.c:(.text+0x18ab): undefined reference to `crc32'
pigz.c:(.text+0x18d3): undefined reference to `adler32'
pigz.c:(.text+0x1925): undefined reference to `crc32'
pigz.c:(.text+0x19a3): undefined reference to `deflatePrime'
pigz.c:(.text+0x19c4): undefined reference to `deflatePending'
pigz.c:(.text+0x1bee): undefined reference to `deflateReset'
pigz.c:(.text+0x1c03): undefined reference to `deflateParams'
pigz.c:(.text+0x1c0d): undefined reference to `adler32'
pigz.c:(.text+0x1c1a): undefined reference to `adler32'
pigz.c:(.text+0x1d88): undefined reference to `deflateEnd'
pigz.o: In function `get_header':
pigz.c:(.text+0x2ca9): undefined reference to `crc32'
pigz.c:(.text+0x2d4e): undefined reference to `crc32'
pigz.c:(.text+0x2d97): undefined reference to `crc32'
pigz.c:(.text+0x2e07): undefined reference to `crc32'
pigz.c:(.text+0x2e4e): undefined reference to `crc32'
pigz.o:pigz.c:(.text+0x3030): more undefined references to `crc32' follow
pigz.o: In function `write_thread':
pigz.c:(.text+0x6f38): undefined reference to `adler32'
pigz.o: In function `single_compress.part.11':
pigz.c:(.text+0x701d): undefined reference to `deflateReset'
pigz.c:(.text+0x7031): undefined reference to `deflateParams'
pigz.c:(.text+0x7067): undefined reference to `crc32'
pigz.c:(.text+0x732b): undefined reference to `deflateReset'
pigz.c:(.text+0x7372): undefined reference to `crc32'
pigz.c:(.text+0x73a1): undefined reference to `deflate'
pigz.c:(.text+0x7493): undefined reference to `crc32'
pigz.c:(.text+0x74cd): undefined reference to `deflate'
pigz.c:(.text+0x7587): undefined reference to `deflatePending'
pigz.c:(.text+0x75bb): undefined reference to `deflatePrime'
pigz.c:(.text+0x75e0): undefined reference to `deflatePending'
pigz.c:(.text+0x760f): undefined reference to `deflate'
pigz.c:(.text+0x76fe): undefined reference to `deflate'
pigz.c:(.text+0x777d): undefined reference to `adler32'
pigz.c:(.text+0x7acd): undefined reference to `crc32'
pigz.c:(.text+0x7b06): undefined reference to `adler32'
pigz.c:(.text+0x7b47): undefined reference to `crc32'
pigz.c:(.text+0x7b99): undefined reference to `adler32'
pigz.c:(.text+0x7bc8): undefined reference to `deflate'
pigz.c:(.text+0x7d0a): undefined reference to `adler32'
pigz.c:(.text+0x7f40): undefined reference to `deflateInit2_'
pigz.c:(.text+0x8089): undefined reference to `adler32'
pigz.o: In function `option':
pigz.c:(.text+0x832d): undefined reference to `deflateEnd'
pigz.c:(.text+0x88a3): undefined reference to `deflateEnd'
pigz.o: In function `outb':
pigz.c:(.text+0x8c21): undefined reference to `crc32'
pigz.c:(.text+0x8cb1): undefined reference to `adler32'
pigz.o: In function `infchk':
pigz.c:(.text+0x8dad): undefined reference to `crc32'
pigz.c:(.text+0x8dec): undefined reference to `inflateBackInit_'
pigz.c:(.text+0x8e2a): undefined reference to `inflateBack'
pigz.c:(.text+0x8e34): undefined reference to `inflateBackEnd'
pigz.c:(.text+0x9037): undefined reference to `adler32'
pigz.o: In function `main':
pigz.c:(.text.startup+0xcb): undefined reference to `deflateEnd'
collect2: ld returned 1 exit status
make: *** [pigz] Error 1
