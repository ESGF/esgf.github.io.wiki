ESGF components build procedure: (esgf-node-manager as an example)

 * 1/ git clone https://github.com/ESGF/esgf-node-manager.git
 * 2/ cd esgf-node-manager
 * 3/ git branch --set-upstream devel origin/devel
 * 4/ git checkout (devel|master|...)
 * 5/ git pull
 * 6/ ant make_dist

Remember the build order:

 * esgf-node-manager
 * esgf-security
 * esg-orp
 * esgf-idp
 * esg-search
 * esgf-web-fe
 * esgf-dashboard
 * esgf-desktop 