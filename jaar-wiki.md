Welcome to the jaar wiki!

Software notes:

Classes and stored procedure of note:

from src.contract.member import (
    MemberName,
    MemberUnit,
    MemberLink,
    MemberUnitExternalMetrics,
)

from src.contract.group import (
    GroupLink,
    GroupName,
    GroupUnit,
)

from src.contract.required_idea import (
    AcptFactCore,
    AcptFactUnit,
    AcptFactUnit,
    RequiredHeir,
    RequiredUnit,
    SuffFactUnit
)

from src.contract.required_assign import (
    AssignedUnit,
    AssignedHeir,
)

from src.contract.tree_metrics import TreeMetrics

from src.contract.x_func import x_get_json

from src.contract.idea import IdeaCore, IdeaKid, IdeaRoot, IdeaAttrHolder

from src.contract.hreg_time import (
    _get_time_hreg_src_idea,
    get_time_min_from_dt as hreg_get_time_min_from_dt,
    convert1440toReadableTime,
    get_number_with_postfix,
    get_jajatime_legible_from_dt,
)

from src.contract.lemma import Lemmas

from src.contract.road import (
    Road
    get_walk_from_road,
    is_sub_road,
    road_validate,
    change_road,
    get_terminus_node_from_road,
    find_replace_road_key_dict,
    get_ancestor_roads,
    get_global_root_label as root_label,
    get_road_from_nodes,
    get_all_road_nodes,
    get_forefather_roads,
)

from src.contract.origin import originunit_get_from_dict, originunit_shop, OriginUnit

from copy import deepcopy as copy_deepcopy

from src.contract.x_func import (
    save_file as x_func_save_file,
    dir_files as x_func_dir_files,
    open_file as x_func_open_file,
    get_meld_weight,
)
