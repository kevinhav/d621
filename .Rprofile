source("renv/activate.R")

# Install from the same dated Posit Package Manager snapshot recorded in
# renv.lock, so renv::install() gets versions (and prebuilt Windows/macOS
# binaries) consistent with the rest of the lockfile.
local({
  repos <- tryCatch(
    renv::lockfile_read("renv.lock")$R$Repositories,
    error = function(e) NULL
  )
  if (length(repos)) {
    options(repos = unlist(repos))
  }
})
