the.

>**Noe:** TeCloudFormationmplae(`cfn-dynamic-port-acces.yaml`) alrady suppotSAML natvely via the `SAMLProviderAr`parameter. When you provie the SAML provder ARN during deployment, the endpoint is created with both mutual certiicate + deatd (SAML) autheication.N manal endoint modification i neededyus "E"itif yu have Ogs)or **"Enable"** 
4.Watfr ito itialize(~30 econds5You'lladnIAMashbadL → **"Create group"**ach one by one````````access and description Lfsidba
following Password: Gerateon-tietha yocanhar wihthiser"****
6. **Copy the one-time password shown — you'll need it for first loginCheck****AND**** onhg asignmensceen.Lfsidba`on fr AWS Cliet VPN`

**Why these values:**
- ACS URL `http://127.0.0.1:35001` — This is where the AWS VPN Client listens locally for the SAML response after browser-based login
- Audience `urn:amazon:webservices:clientvpn` — Standard audience URI that Client VPN expects. Under **AWS access portal details**: Leave Application URL empty, set visibility to **"Not visible"** (users connect via VPN client, not the web portal)
5d/upate>  →`${user:groups}` mppngsends group membership to .Wihuthis,the `s`fild in the Connect Handler Lada vent wll be emtyGoupOpage edCik he"Groups"** tbin the assignment dialog
.Check all :5licationGoback o t'smainpage
2. In the IAM Idnty Center metadata34sKpfile — yundi for tnextstp(not Identity Center) search "IAM" in console
2. Left sidebar → 3Fill in:

| Field | Value |
|-------|-------|
| |  |||  ||| Cick **"Chosefile"** → selec t |
45. **CpyProvider **
  ``
   YOUR_
   ``Dpoy wthEbedUseARN mshAMLPodrArnprmrwhelyg CloudForm stack:
```bashascloformcr-sak \--sack-nameNHA-N-AF\
--tmpat-bodfil://cf-ynamic-r-accessyam\
--capabitsCAABILITY_AMED_IAM\ --paramrs\
ParmeterKy=SAMLProvirArn,PamerVl=ar:aws:m::ACCONT_ID:saml-prvide/ClieVPN-IdP \
  --rginp-su-1
```

Ifpdgsak:

```bsh
scfu-stack \
--stck-mNHA--ANF\
---dyfi//cfn-dnoess.yml \--pbs PABILITY_NAMED_IAM \-amrs \PamrKey=,PameterValue=ar \  --region ap-south-1
>⚠️ AddSAML o a exsgct-onlywill **** th edpoinnew enptID). You'nd odowloaa nw `.ovpn` onfiguionfle0Downloa .ovpn nd Connec

Aftrstack depys/pes:

1. Dwloadth new `.ovn` config fie (see the min sting guide)2. theclin ctand key t`.pn` fle as bfoe
3.**lsodhis line** befor`<cr>`block(requir fr SAML)      uh-fate```
4.On**AW VPN Clet**→importthenw proie→click**Connect**
5.A**brows wndow pes**→Identty Centogin pg
6.Entusame passwrd7.Onfirtlgin, senwpasswowpromte
8. Afer succss,browsr shws"on successful" and clses
9. VPN clie shows **Cnected**

> **Note:**SAML- loginly worksit AW VPN Client.Tunnelblck and OpenVPNConnet d ot support SAML/edeat auth1Disconnec bwus(oaammtheam min).Allowed --------Ts wth:
```bash
c-zv - 10 10.100.1.100 <port>
```

Water cnnecting fobfore teg2`devops-`2
- : ["Developers", "DBAdmins"]
  - `assgn_ip`and `rule_ids` ppateaer~1 min

3. **Nework Firwall**→Rule `POC-Dynam-UsAcss`
 - Sows pr-uerPASS rules theur'sassignd IP

---

## Toubleshoog

|IssSoluionBrwser doesn't open when connectin | Add `auth-federate` lne to `.ovp`ie. UseAWSCnt (o OpenVPNC). |
| "Accesened" o "Appliation not auhorized"Veify u'sgru is assigndt theAMLappicati (Step 6)s howase inlo Checkattribappg:`membO`→`${:gups}`(tep 5)"InvadSAMLresne" rror VerifyCS URL is `htp://127.0.0.1:35001` and udene is`rn:amazon:webvces:cntvn` getswro prissiosGrop namsarase-snsiv. Enurethy atch xactlybetweedDynamDB`GroupPmos`abl. →DynamDB → SQSRuWterles creo allwedly