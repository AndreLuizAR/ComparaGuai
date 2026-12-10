$repo = Get-ChildItem "C:\Projetos" -Directory | Where-Object { $_.Name -ne "comparaguai-core" -and (Test-Path (Join-Path $_.FullName "README.md")) } | Select-Object -First 1
Set-Location $repo.FullName
Get-Clipboard -Raw | Set-Content -Path "README.md" -Encoding UTF8
git add README.md && git commit -m "docs: atualiza README com busca multi-fonte, auditoria de ofertas e streaming" && git push origin main
