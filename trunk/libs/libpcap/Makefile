LIBPCAP_VERSION=1.11.1
SRC_NAME=libpcap-1.X.X

all: config_test
	$(MAKE) -j$(HOST_NCPU) -C $(SRC_NAME)

# Store the configured source version in the stamp.  The old stamp was empty,
# so it must not suppress configure after the source tree is upgraded.
config_test:
	@if [ ! -f ./config_done ] || [ "$$(cat ./config_done 2>/dev/null)" != "$(LIBPCAP_VERSION)" ]; then \
		rm -f ./config_done; \
		if [ -f $(SRC_NAME)/Makefile ]; then \
			$(MAKE) -C $(SRC_NAME) distclean || exit $$?; \
		fi; \
		$(MAKE) configure && printf '%s\n' "$(LIBPCAP_VERSION)" > ./config_done; \
	else \
		echo "the same configuration ($(LIBPCAP_VERSION))"; \
	fi

configure:
	( cd $(SRC_NAME) ; \
	ac_cv_netfilter_can_compile=no \
	./configure \
		--prefix= \
		--disable-shared \
		--disable-yydebug \
		--disable-usb \
		--disable-dbus \
		--disable-bluetooth \
		--disable-netmap \
		--disable-rdma \
		--with-pcap=linux \
		--without-dag \
		--without-septel \
		--without-libnl \
		--without-snf \
		--host=$(HOST_TARGET) \
		--build=$(HOST_BUILD) ; \
	)

clean:
	if [ -f $(SRC_NAME)/Makefile ] ; then \
		$(MAKE) -C $(SRC_NAME) distclean ; \
	fi ; \
	rm -f config_done

install:
	$(MAKE) -C $(SRC_NAME) install DESTDIR=$(STAGEDIR) ;
	rm -f $(DESTDIR)/lib/libpcap.so* ;

romfs:
