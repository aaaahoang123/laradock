FROM ghcr.io/eugeny/tabby-web:latest

# Workaround for upstream Eugeny/tabby-web issues #102 / #117:
# The prebuilt image nests bundled app-dist files inside a tmp* subdirectory
# (e.g. /app-dist/1.0.187-nightly.1/tmpXXXXXX/tabby-web-container/...).
# Flatten any tmp* directories into their parent version directory.
RUN for ver_dir in /app-dist/*; do \
      [ -d "$ver_dir" ] || continue; \
      for tmp_dir in "$ver_dir"/tmp*; do \
        [ -d "$tmp_dir" ] || continue; \
        mv "$tmp_dir"/* "$ver_dir"/ && rmdir "$tmp_dir"; \
      done; \
    done
