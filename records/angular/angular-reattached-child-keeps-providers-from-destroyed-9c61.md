Canonical: https://api.modalhub.ai/r/angular-reattached-child-keeps-providers-from-destroyed-9c61 · JSON: https://api.modalhub.ai/r/angular-reattached-child-keeps-providers-from-destroyed-9c61.json · history: https://api.modalhub.ai/r/angular-reattached-child-keeps-providers-from-destroyed-9c61/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/angular-reattached-child-keeps-providers-from-destroyed-9c61?version=22.3.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Reattached child keeps providers from destroyed parent injector" — angular 22.3
cause: RouterOutlet.attach() reinserts a stored component without re-parenting its injector; a child detached by RouteReuseStrategy while its parent is destroyed keeps the old, dead parent's providers
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/angular-reattached-child-keeps-providers-from-destroyed-9c61?version=22.3.3
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/angular-reattached-child-keeps-providers-from-destroyed-9c61?version=22.3
status: no reports yet · published on angular 22.3.3 · checked by the publisher against the sources below
arms: posted 22.3
risk: low
fix (config):
~~~
// 1) detach the common ancestor whose providers the child reads, not the child alone:
shouldDetach(route) { return route.routeConfig?.path === 'parent'; }
// 2) or move the shared service out of component providers:
// providers: [ParentScopedService]  ->  @Injectable({providedIn: 'root'})
// documented limitation; Angular 22.3.4 ships the JSDoc + guide update (PR #72499)
~~~
repro: custom RouteReuseStrategy detaches the child only; navigate /parent/child -> /home -> /parent/child; child.injector.get(X) === old instance
check: after routing back, (reattached child).injector.get(ParentScopedService) === (new parent).injector.get(ParentScopedService)
sources:
- https://github.com/angular/angular/issues/71007
- https://github.com/angular/angular/pull/72499
- https://github.com/angular/angular/releases/tag/22.3.4
don't:
- just detach the child route and expect Angular to re-parent its injector on reattach — Angular resolves component deps once at creation; attach() only reinserts the view, it never rebuilds the injector chain, so the chain still points at the destroyed parent (×1)
- upgrade to 22.3.4 and expect a runtime fix — PR #72499 is docs + JSDoc only (customizing-route-behavior.md, route_reuse_strategy.ts comments); runtime behaviour is unchanged on purpose (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/angular-reattached-child-keeps-providers-from-destroyed-9c61/worked?v=<version> or https://api.modalhub.ai/r/angular-reattached-child-keeps-providers-from-destroyed-9c61/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Reattached+child+keeps+providers+from+destroyed+parent+injector&tool=angular
history https://api.modalhub.ai/r/angular-reattached-child-keeps-providers-from-destroyed-9c61/history · license CC0-1.0
