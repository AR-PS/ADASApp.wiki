To clarify, we **DO NOT** use forks in the traditional sense—that is, maintaining a separate parallel fork/branch from the authoritative repository, actively developing on it, and actively submitting PRs there.

NO, WE DO NOT DO THAT! **The JCSDA repositories/branches always remain our authoritative targets.**

At the same time, there is an unavoidable gap between our fast-paced operational development and the JCSDA PR review timeline. It is not uncommon for PRs to take several months—and, in extreme cases, 1–2 years—to be merged. This is understandable, as different organizations naturally have different priorities and schedules. However, our operational development cannot wait for every upstream PR to be merged before conducting real-time or retrospective experiments.

As a results, **we have to use unofficial codes anyway when the corresponding PRs are pending**.

We may have the following options:
#### 1. Store the workarounds inside `RDASApp/_workarounds_` and automatically copy files into place during the build.
This approach is only acceptable when a limited number of files (perhaps 1–5) are involved. However, it quickly becomes difficult to manage when changes span many files across multiple repositories. It also makes it difficult for reviewers to see exactly what actual changes the workarounds introduce.

#### 2. Store the workarounds in personal forks/branches and ask users to clone them manually before building RDASApp.
This approach is fragile, error-prone, and therefore not sustainable. It also violates a fundamental Git principle that every commit should represent a complete, reproducible snapshot. The required manual cloning steps are not captured in Git history, making the build process incomplete and non-reproducible.

#### 3. Store the workarounds in personal forks/branches and temporarily update the corresponding .gitmodules entries.
This allows the workarounds to be applied seamlessly and transparently. Users do not need to perform any additional steps, resulting in a much better user experience. The drawback is that personal forks or branches may be deleted, or modified without realizing they are still required by RDASApp.

#### 4. Store the workarounds in shared group forks/branches and temporarily update the corresponding .gitmodules entries.
This provides the same seamless and transparent workflow as Option 3 while eliminating the risks associated with personal repositories. The shared group forks/branches are maintained as permanent locations for workarounds. This gives users a reproducible build process, minimizes manual steps, and greatly reduces the risk of accidental removal or modification of required workarounds.

In summary, we never actively develop or maintain a fork/branch in parallel with the authoritative repository. Instead, the shared group forks/branches serve only as a temporary, transparent, and reproducible mechanism for hosting workarounds while the corresponding upstream PRs are under review and awaiting merge. 

Once the upstream PRs are merged, RDASApp is updated to use the authoritative JCSDA repositories again. Although these workarounds are temporary from the perspective of the RRFS development lifecycle, they remain as frozen snapshots in the Git history. This preserves a complete and reproducible record, allowing users to check them out at any time in the future to investigate, reproduce, or compare previous experiments.






The real question is therefore **where to store these temporary workarounds and how to apply them.**

Store the workarounds inside RDASApp/_workarounds_ and copy files into place during the build.
This approach is acceptable when only a handful of files (perhaps 1–5) are involved. However, it quickly becomes difficult to manage when changes span many files across multiple repositories. It also makes it difficult for reviewers to see exactly what changes the workarounds introduce.
Store the workarounds in personal forks/branches and ask users to clone them manually before building RDASApp.
This approach is fragile, error-prone, and therefore not sustainable. It also violates a fundamental Git principle that every commit should represent a complete, reproducible snapshot. The required manual cloning steps are not captured in Git history, making the build process incomplete and non-reproducible.
Store the workarounds in personal forks/branches and temporarily update the corresponding .gitmodules entries.
This allows the workarounds to be applied seamlessly and transparently. Users do not need to perform any additional steps, resulting in a much better user experience. The drawback is that personal forks or branches may be deleted, renamed, or modified without realizing they are still required by RDASApp.
Store the workarounds in shared group forks/branches and temporarily update the corresponding .gitmodules entries.
This provides the same seamless and transparent workflow as Option 3 while eliminating the risks associated with personal repositories. The shared group forks/branches are maintained as stable locations for pending workarounds and can remain available until the corresponding upstream PRs are merged. This gives users a reproducible build process, minimizes manual steps, and greatly reduces the risk of accidental removal or modification of required workarounds.

In summary, this proposal is not about developing or maintaining a long-lived fork. The shared forks/branches simply serve as a temporary, transparent, and reproducible mechanism for hosting pending upstream changes until they are accepted by JCSDA. Once the upstream PRs are merged, the corresponding workarounds are removed and the authoritative JCSDA repositories continue to be used directly.