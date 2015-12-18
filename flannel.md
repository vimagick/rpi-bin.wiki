```
git clone https://github.com/coreos/flannel.git
cd flannel
vi build
# -GLDFLAGS="-X $(linker_dashX github.com/coreos/flannel/version.Version ${VERSION})"
# +GLDFLAGS="-X $(linker_dashX github.com/coreos/flannel/version.Version ${VERSION}) -s -extldflags -static"
./build
file ./bin/flanneld
```